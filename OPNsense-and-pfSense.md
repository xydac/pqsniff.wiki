pqsniff runs on OPNsense and pfSense (both FreeBSD, amd64) since 0.3.0. On the firewall it sees
every connection between your LAN and the internet, so one process on the LAN interface covers
the whole network. This page installs it, tries it, and keeps it running across reboots.

## 1. Get a shell

- **OPNsense**: enable SSH under System → Settings → Administration → Secure Shell (allow root
  login, or log in as an admin user and `sudo su`). Or use the console and pick option 8, Shell.
- **pfSense**: Diagnostics → Command Prompt works for one-off commands. For the steps below, enable
  SSH under System → Advanced → Admin Access, or pick option 8, Shell, on the console.

## 2. Install the binary

Third-party programs go in `/usr/local/bin` on FreeBSD:

```sh
cd /tmp
fetch https://github.com/xydac/pqsniff/releases/latest/download/pqsniff-x86_64-unknown-freebsd
fetch https://github.com/xydac/pqsniff/releases/latest/download/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
mkdir -p /usr/local/bin
install -m 755 pqsniff-x86_64-unknown-freebsd /usr/local/bin/pqsniff
pqsniff -V
```

## 3. Pick the interface

Use the network card of your LAN, as FreeBSD names it: `igb1`, `em1`, `ix1`, `vtnet1` (on a
VM) and so on. OPNsense shows it under Interfaces → Assignments, pfSense under
Interfaces → Assignments too; `ifconfig -l` lists them all. A VLAN interface works
(`vlan0.10` on OPNsense, `igb1.10` on pfSense).

Watch the LAN, not the WAN:

- the LAN side still has the devices' own IP and MAC addresses, so the report can tell
  devices apart (the WAN side only sees the firewall's address after NAT);
- a PPPoE WAN (`pppoe0`) isn't an Ethernet interface, and pqsniff refuses it. So are `lo0`,
  WireGuard (`wg0`), OpenVPN (`ovpn*`) and IPsec (`enc0`).

## 4. Try it

```sh
pqsniff -i igb1 --no-promisc --tui
```

Open a few websites on a phone or laptop on the LAN; the dashboard fills in. `q` quits. Without
`--tui` it prints one colored line per connection.

`--no-promisc` because the firewall already receives every packet it routes. Leave it out only
when the interface is a switch mirror (SPAN) port.

## 5. Keep it running

`daemon` (part of FreeBSD) runs pqsniff in the background and restarts it if it stops. `-d`
writes one JSON log file per hour:

```sh
mkdir -p /var/log/pqsniff
daemon -f -r -P /var/run/pqsniff.pid -o /var/log/pqsniff/pqsniff.err \
  /usr/local/bin/pqsniff -i igb1 -d /var/log/pqsniff --no-promisc
```

Stop it with `pkill -F /var/run/pqsniff.pid`. `-f` detaches it from your SSH session, `-r`
restarts it if it exits, and its error messages go to `pqsniff.err`.

### Start it at boot

**OPNsense** runs every script in `/usr/local/etc/rc.syshook.d/start/` at boot. Save this as
`/usr/local/etc/rc.syshook.d/start/90-pqsniff` and set `IFACES`:

```sh
#!/bin/sh
# pqsniff on each interface, logs in /var/log/pqsniff/<interface>/, 7 days kept.
IFACES="igb1"
# stop the copy started earlier (if any) and wait until it is gone
stop() { [ -f "$1" ] && pid=$(cat "$1") && kill "$pid" 2>/dev/null && pwait "$pid" 2>/dev/null; }
for i in $IFACES; do
	mkdir -p /var/log/pqsniff/$i
	stop /var/run/pqsniff-$i.pid
	daemon -f -r -P /var/run/pqsniff-$i.pid -o /var/log/pqsniff/$i/pqsniff.err \
		/usr/local/bin/pqsniff -i $i -d /var/log/pqsniff/$i --no-promisc
done
# hourly cleanup: delete logs older than 7 days
stop /var/run/pqsniff-clean.pid
daemon -f -P /var/run/pqsniff-clean.pid /bin/sh -c \
	'trap "kill \$p; exit" TERM; while :; do find /var/log/pqsniff -name "tls-*.jsonl" -mmin +10080 -delete; sleep 3600 & p=$!; wait; done'
```

```sh
chmod +x /usr/local/etc/rc.syshook.d/start/90-pqsniff
/usr/local/etc/rc.syshook.d/start/90-pqsniff     # start it now
pgrep -lf pqsniff
```

Running the script again restarts everything, so it is also how you apply a change to `IFACES`.

**pfSense**: install the Shellcmd package (System → Package Manager) and add a `shellcmd` entry
that runs the same script, saved somewhere like `/usr/local/etc/pqsniff.sh`.

### Several interfaces

List them all in `IFACES` (`IFACES="igb1 vlan0.10 vlan0.20"`). Each gets its own process and
its own log directory: with `-d`, file names are only `tls-YYYYmmdd-HH.jsonl`, so two processes
must not share a directory. The logs don't record the interface; the directory name does.
[[Monitoring multiple bridges]] has more on reading them together.

## 6. Look at the logs

```sh
pqsniff --report /var/log/pqsniff/*/*.jsonl                 # every interface
pqsniff --report -f '!pq' /var/log/pqsniff/igb1/*.jsonl     # what isn't post-quantum yet
```

Or copy them to your computer and run the same `--report` there (Linux, macOS, FreeBSD):

```sh
scp -r root@192.168.1.1:/var/log/pqsniff ./firewall-logs
pqsniff --report firewall-logs/*/*.jsonl
```

## Notes

- A log line is a few hundred bytes per connection, so a busy home network writes a few MB a
  day. If `/var/log` is a RAM disk (an option under System → Settings → Miscellaneous on
  OPNsense), the logs are lost on reboot; shorten the cleanup (`-mmin +1440` = 1 day) so they
  don't fill it.
- pqsniff only reads handshakes; it doesn't block or change traffic.
- An IPS running in inline (netmap) mode on the same interface, such as Suricata IPS or
  Zenarmor, may take packets before pqsniff sees them. If the dashboard stays empty, try
  another interface or the IDS (not IPS) mode.
- Only amd64 builds are published. On ARM, build from source with `cargo build --release`.
