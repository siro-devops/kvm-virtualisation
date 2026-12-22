# KVM Virtualisation Lab: Ubuntu 22.04 host, bridged VMs, snapshots

Host `kvm1` on Ubuntu 22.04 with `libvirt`, QEMU and a netplan-managed bridge. Two guests
managed entirely from the CLI. Written up as support incidents, not as a how-to.

---

## Build

```bash
sudo apt install -y qemu-kvm libvirt-daemon-system virtinst bridge-utils
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt,kvm $USER

virt-install \
  --name vm1 --memory 2048 --vcpus 2 \
  --disk path=/var/lib/libvirt/images/vm1.qcow2,size=10,format=qcow2 \
  --os-variant ubuntu22.04 \
  --network bridge=br0,model=virtio \
  --graphics none --console pty,target_type=serial \
  --location https://releases.ubuntu.com/22.04/ubuntu-22.04.4-live-server-amd64.iso
```

Bridge on the host:

```yaml
# /etc/netplan/01-br0.yaml
network:
  version: 2
  ethernets:
    eth0: {dhcp4: false}
  bridges:
    br0:
      interfaces: [eth0]
      dhcp4: true
```

```bash
sudo netplan try      # auto-reverts in 120s if the config breaks the session
sudo netplan apply
ip -d link show br0
```

---

## INCIDENT 1: Guest attached to the default NAT network; fails to start, then has no LAN connectivity

**Symptom.** `virsh start vm1` fails:

```
error: Failed to start domain 'vm1'
error: Requested operation is not valid: network 'default' is not active
```

After starting the default network to get past that error, the guest boots with a
`192.168.122.x` address and can reach the internet through the host's NAT, but it cannot
reach anything on the LAN and nothing on the LAN can reach it.

**Evidence.**
- `virsh net-list --all`, `default` present, `inactive`, `autostart: no`.
- `virsh domiflist vm1`, NIC attached to network `default`, not `br0`.
- `journalctl -u libvirtd --since -10min`, `Network default is not active` at start time.
- `virsh net-info default`, `Active: no`, `Autostart: no`.
- `ip -d link show br0`, bridge present, `eth0` enslaved. The bridge built for this guest is
  healthy; the guest is simply not attached to it.
- `bridge link`, no vnet interface under `br0` (it would be under `virbr0` for the NAT
  network).

**Root cause.** Two faults from the same misconfiguration: the guest's interface was pointed
at libvirt's default NAT network rather than the bridge built for it, and that network was
neither running nor set to autostart. `libvirtd` was healthy, the domain referenced an
inactive network. Once the default network was started, the guest booted on NAT instead of
the LAN segment, which is why it had internet but not LAN connectivity.

**Fix.** Move the guest to the bridge, and start/autostart the default network as a fallback:

```bash
virsh net-start default
virsh net-autostart default
virsh edit vm1        # <interface type='bridge'><source bridge='br0'/>
virsh start vm1
```

**Verification.** `virsh list` shows `running`; `virsh domiflist vm1` reports `br0`;
`bridge link` shows the vnet interface under `br0`; `virsh domifaddr vm1 --source lease`
returns a lease on the LAN subnet; the guest reaches the gateway and an external host; and
the guest survives a host reboot with autostart set.

**Customer-facing reply.**
> The VM was configured to use libvirt's private NAT network, which was stopped and not set
> to start automatically, so libvirt refused to boot the domain. Once I started that network
> the guest booted, but on NAT rather than your LAN, so it could reach the internet but not
> anything on your local network. I switched the guest to the `br0` bridge so it sits
> directly on your LAN, started the default network as a fallback and set both to autostart
> so this does not recur after a host reboot. The guest is up, has a lease on your subnet,
> and reaches the gateway. If you would rather it stay behind NAT, say so and I will move it
> back, but then it will not be reachable from the LAN without a forwarding rule.

---

## INCIDENT 2: Start fails with storage permission denied

**Symptom.**

```
error: Cannot access storage file '/home/ops/vm-disks/vm2.qcow2': Permission denied
```

**Evidence.**
- `ls -l /home/ops/vm-disks/vm2.qcow2`, owned by `ops:ops`, mode `0600`, fine for the shell.
- `ls -ld /home/ops`, mode `0700`. The `libvirt-qemu` user cannot traverse it.
- `journalctl -u libvirtd`, qemu process launched as `libvirt-qemu`, then failed on open.
- `sudo -u libvirt-qemu test -r /home/ops/vm-disks/vm2.qcow2`, reproduced the failure
  outside libvirt, which isolated it to filesystem permissions, not SELinux or AppArmor.

**Root cause.** The image was under a home directory with `0700` permissions. The shell user
could read it; the `libvirt-qemu` account could not traverse the path.

**Fix.** Moved the image to `/var/lib/libvirt/images/`, which libvirt already owns with the
correct permissions and which its AppArmor profile permits:

```bash
sudo mv /home/ops/vm-disks/vm2.qcow2 /var/lib/libvirt/images/
sudo virsh blockresize vm2 --path /var/lib/libvirt/images/vm2.qcow2 10G  # if size changed
sudo virsh edit vm2   # update <disk><source file='...'/>
```

Considered and rejected: `chmod o+x /home/ops`. It would have worked and would have exposed
every path under that home to every local account. Moving the image is the correct fix.

**Verification.** `sudo -u libvirt-qemu test -r <path>` succeeds, `virsh start vm2` succeeds,
`virsh domblklist vm2` shows the new path, and a snapshot-then-restore cycle completes.

**Customer-facing reply.**
> The VM disk was stored under a home directory that only its owner can enter. The VM runs as
> a separate system account and could not reach the file, so libvirt refused to start it. I
> moved the image to the standard libvirt storage location where permissions and the
> mandatory access control profile already allow it, and updated the domain definition.
> The VM starts and snapshots work. I did not loosen your home directory permissions that
> would have fixed the symptom while opening every file in that account to other local users.

---

<!-- HOLD — delete this section unless you have captured:
     lsmod | grep br_netfilter, sysctl net.bridge.bridge-nf-call-iptables,
     and the nftables forward drop-rule counter before and after the fix. -->

## INCIDENT 3: Guest on br0 never gets a DHCP lease

**Symptom.** Guest is attached to `br0` (confirmed with `virsh domiflist vm1`), boots, but
`ip a` shows no address on its interface. `virsh domifaddr vm1 --source lease` returns
nothing.

**Precondition bridge filtering is active.** Not on by default on Ubuntu; container
runtimes load `br_netfilter`.

```bash
lsmod | grep br_netfilter
sysctl net.bridge.bridge-nf-call-iptables
```

**Evidence.**
- `virsh domiflist vm1`, interface on `br0`, model virtio. Correct.
- `ip -d link show br0` on the host, bridge present, `eth0` enslaved. Correct.
- On the guest console: `sudo tcpdump -ni eth0 'udp port 67 or 68'`, DHCP DISCOVER leaving,
  no OFFER arriving.
- On the host: `sudo tcpdump -ni br0 'udp port 67 or 68'`, DISCOVER arriving, no OFFER
  returning toward the guest.
- `nft list ruleset -a`, default-deny forward policy, no rule permitting DHCP on `br0`; the
  drop counter increments as the packets arrive.

**Root cause.** Bridged DHCP traffic was being dropped by the host firewall at the **forward**
hook. With `br_netfilter` loaded and `bridge-nf-call-iptables=1`, frames traversing the
bridge are passed to netfilter's forward path. The default-deny forward policy dropped the
DHCP DISCOVER before it reached the physical network. The guest was sending correctly; the
host was discarding at a layer that does not appear in the guest's logs.

**Fix.** Allow DHCP on the bridge in the **forward** chain, scoped to `br0`:

```bash
sudo nft add rule inet filter forward iifname "br0" udp dport 67 accept
sudo nft add rule inet filter forward iifname "br0" udp sport 67 udp dport 68 accept
```

The `forward` hook is the correction: bridged frames do not traverse `input`, so input rules
would never match.

**Verification.** Guest `ip a` shows a lease; `virsh domifaddr vm1 --source lease` returns
the address; `tcpdump` on both sides shows DISCOVER, OFFER, REQUEST, ACK; the forward drop
counter stops incrementing; non-DHCP inbound traffic to the guest from outside is still
blocked; `lsmod | grep br_netfilter` is still loaded, the fix was scoped rules, not
disabling bridge filtering.

**Customer-facing reply.**
> The guest was not getting an IP because the host firewall was dropping its DHCP traffic at
> the bridge forward path. This happens when bridge filtering is active, the kernel module
> that lets the host firewall see bridged traffic is loaded by container runtimes, so it can
> be on without anyone having configured it deliberately. I confirmed the module and the
> sysctl were active, saw the drop counter incrementing on the DHCP packets, and added rules
> allowing DHCP on the bridge interface in the forward chain only. The guest now gets a
> lease, and inbound access to it from outside is still blocked. I did not disable bridge
> filtering, that would have removed host firewall protection for every guest on this host.

<!-- END HOLD -->

---

## Snapshots: what they do and do not protect

```bash
virsh snapshot-create-as vm1 clean-boot "post-install, updates applied"
virsh snapshot-list vm1
virsh snapshot-revert vm1 clean-boot
virsh snapshot-delete vm1 clean-boot
```

Internal snapshots with a qcow2 chain are fine for a short revert window and are not a backup:
they live inside the same image file, so a lost or corrupted image takes the snapshots with
it. `virsh snapshot-info vm1` confirms the snapshot is `internal` before relying on it.
