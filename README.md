# Mullvad WireGuard gateway for Qubes OS

(The docs and part of the playbook code are AI generated)

`mullvad.yml` creates `sys-mullvad-vpn`, a Fedora StandaloneVM that provides network access through Mullvad. To use it, set an AppVM's **NetVM** (the qube that provides its network connection) to `sys-mullvad-vpn`. The playbook does not change any AppVM's NetVM or the system-wide default. With the default settings, the network path is:

```text
AppVM → sys-mullvad-vpn → sys-firewall → sys-net
```

## Before you run it

- Run [Qubes Ansible](https://github.com/QubesOS/qubes-ansible#installation) from dom0. This playbook was developed for Qubes OS 4.3. If your management disposable uses a Fedora TemplateVM, install `qubes-ansible-vm` in that TemplateVM.
- By default the playbook clones `fedora-44-xfce` to create `sys-mullvad-vpn`. It installs WireGuard in the new StandaloneVM, not in `fedora-44-xfce`. Update the StandaloneVM separately.
- You need an active Mullvad account with a free device slot. On the first run, `sys-mullvad-vpn` uses `sys-firewall` to download WireGuard tools and register its public key with Mullvad. Only **after registration** does the playbook restrict which server the VPN qube can contact.
- **Use a new qube name and leave other qubes disconnected from it during setup.** The playbook replaces the rules you would see in `qvm-firewall sys-mullvad-vpn list`. It does not replace the rules for other qubes that use `sys-firewall`.

## Run the playbook

Download in a networked qube. Review `mullvad.yml` before transferring it to dom0: it runs code with dom0's authority. From the directory containing the reviewed file in dom0, run:

```sh
ansible-playbook mullvad.yml
```

No inventory or companion playbook is required. Choose a city by number or code. Enter keeps the previous choice, or selects Stockholm on the first run. The playbook saves only the city code in `.mullvad-region` beside the playbook.

On first enrollment, enter your **16-digit Mullvad account number** at the hidden prompt. The gateway generates its own WireGuard private key and submits only the public key for registration. Dom0 and the enrollment helper handle the account number during this step; the playbook does not write it into a config file. Later runs use the gateway's saved tunnel address and skip the prompt.

| Setting | Default | Purpose |
| --- | --- | --- |
| `mullvad_gateway` | `sys-mullvad-vpn` | Name of the StandaloneVM that provides the VPN connection |
| `mullvad_template` | `fedora-44-xfce` | Fedora TemplateVM to clone when creating the VPN qube |
| `mullvad_netvm` | `sys-firewall` | NetVM of the VPN qube; it must run the Qubes firewall service |
| `mullvad_region` | Interactive | `sto`, `ams`, `fra`, `lon`, `nyc`, or `tyo` |

For example, `ansible-playbook mullvad.yml -e mullvad_region=ams` selects Amsterdam without the city prompt. Changing cities briefly interrupts the tunnel; it does not rotate the device key. The relay catalog is a snapshot. If a relay is retired, check the hostname, IP address and public key together against [Mullvad's relay directory](https://api.mullvad.net/www/relays/all/) before updating it.

## What the kill switch covers

Two qubes enforce different rules:

- **Inside `sys-mullvad-vpn`:** When an AppVM sends an IPv4 packet, the VPN qube forwards it only through the WireGuard interface, `wg-mullvad`. If the tunnel stops, the VPN qube drops the packet instead of forwarding it directly to `sys-firewall`. It also drops forwarded IPv6. It sends ordinary DNS requests (UDP or TCP port 53) to Mullvad's DNS server through the tunnel. An app using DNS-over-HTTPS can choose a different DNS server, but its connection still uses the tunnel.
- **Inside `sys-firewall`:** Qubes applies the firewall rules for `sys-mullvad-vpn` in its NetVM. Those rules allow the VPN qube to send packets only to the selected Mullvad server's IPv4 address on UDP port 51820. They drop other outgoing network traffic from that qube. AppVMs can still reach websites because WireGuard carries their traffic inside the allowed connection. Picking another city changes the allowed IP address. These network rules do not change qrexec permissions between qubes.

## Verify from a test qube

Use an AppVM with no important work open. In its Qube Settings, set its NetVM to `sys-mullvad-vpn`. Run these commands **in the test AppVM** with the tunnel up:

```sh
curl --noproxy '*' -4fsS --max-time 10 https://am.i.mullvad.net/connected
curl --noproxy '*' -4sS --max-time 8 -o /dev/null -w 'HTTP %{http_code}\n' https://1.1.1.1/
```

The first should report a Mullvad exit; the second should return a real HTTP status. That second request is your baseline: it uses a numeric IP, so failed DNS cannot make the kill switch appear to work.

With only the test AppVM using `sys-mullvad-vpn`, stop the tunnel from **dom0**. Leave `sys-firewall` connected:

```sh
qvm-run --pass-io sys-mullvad-vpn 'sudo systemctl stop wg-quick@wg-mullvad'
```

Repeat the numeric-IP request in the client. Expect a connection failure and `HTTP 000`. A real HTTP response means traffic escaped: don't attach everyday qubes. Restore the tunnel from dom0 and repeat the Mullvad check in the client:

```sh
qvm-run --pass-io sys-mullvad-vpn 'sudo systemctl start wg-quick@wg-mullvad'
```

These checks cover an established tunnel and a deliberate stop, not every instant of cold boot. To inspect the rules that `sys-firewall` enforces for the VPN qube, run `qvm-firewall sys-mullvad-vpn list` in dom0. Substitute your gateway name in these examples if you changed it.
