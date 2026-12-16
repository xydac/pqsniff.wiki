Your firewall is the one box every connection passes through, which makes it the best place to
answer "how much of my network already uses post-quantum crypto?". From 0.3.0 on, pqsniff runs
on OPNsense and pfSense (both are FreeBSD underneath). One copy on the LAN interface covers every
phone, laptop and smart TV behind it.

By the end of this page you'll have pqsniff installed, you'll have watched it live, and it will
keep logging across reboots. It takes about ten minutes.

> **What pqsniff does and doesn't do:** it reads the parts of TLS, QUIC and SSH handshakes that
> are sent unencrypted, and writes one line per connection. It never blocks or changes traffic,
> and it doesn't keep anything after the handshake: no page contents, no passwords.

## 1. Open a shell on the firewall

Everything below runs as root in a shell.

- **OPNsense**: turn on SSH under *System → Settings → Administration → Secure Shell*, then
  `ssh root@<firewall-ip>`. No SSH? On the console, option **8) Shell** works too.
- **pfSense**: turn on SSH under *System → Advanced → Admin Access*, or use option **8) Shell** on
  the console. (*Diagnostics → Command Prompt* in the web UI is fine for single commands, but
  awkward for the steps below.)

## 2. Install pqsniff

pqsniff is a single binary with no dependencies. Download it, check it, put it in place:

```sh
cd /tmp
fetch https://github.com/xydac/pqsniff/releases/latest/download/pqsniff-x86_64-unknown-freebsd
fetch https://github.com/xydac/pqsniff/releases/latest/download/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS     # should print: pqsniff-x86_64-unknown-freebsd: OK
mkdir -p /usr/local/bin
install -m 755 pqsniff-x86_64-unknown-freebsd /usr/local/bin/pqsniff
pqsniff -V
```

`/usr/local/bin` is where FreeBSD keeps programs that aren't part of the base system, so firmware
updates leave it alone.

## 3. Find your LAN interface

pqsniff needs the FreeBSD name of your LAN network card, such as `igb1`, `em1`, `ix1`, or
`vtnet1` if the firewall is a VM. You'll find it under *Interfaces → Assignments* (both OPNsense
and pfSense), or run `ifconfig -l` to list every interface.

**Why the LAN and not the WAN?** On the LAN side every device still has its own IP and MAC
address, so the report can tell your phone from your TV. On the WAN side everything has already
been NATed to the firewall's address.

VLANs work fine: `vlan0.10` on OPNsense, `igb1.10` on pfSense.

Some interfaces won't work, and pqsniff says so instead of showing nothing: PPPoE (`pppoe0`),
WireGuard (`wg0`), OpenVPN (`ovpn*`), IPsec (`enc0`) and loopback (`lo0`). pqsniff reads Ethernet
frames, and those interfaces carry something else.

## 4. Watch it live

Replace `igb1` with your interface:

```sh
pqsniff -i igb1 --no-promisc --tui
```

Now open a few websites on any device on your network. Connections appear within a second or
two. The dashboard has six tabs (Connections, Overview, Devices, Servers, SSH, Problems): switch
with `1`–`6` or Tab, filter with `/`, quit with `q`. Leave out `--tui` to get one colored line
per connection instead.

**What's `--no-promisc`?** Promiscuous mode makes a network card accept frames addressed to
other machines. A firewall already receives every packet it routes, so it doesn't need that.
Leave the flag out only when the interface is plugged into a switch's mirror (SPAN) port.

## 5. Keep it running

### Just for now

To log in the background until the next reboot, use FreeBSD's built-in `daemon` tool:

```sh
mkdir -p /var/log/pqsniff
daemon -f -r -P /var/run/pqsniff.pid -o /var/log/pqsniff/pqsniff.err \
  /usr/local/bin/pqsniff -i igb1 -d /var/log/pqsniff --no-promisc
```

- `-f` detaches it from your SSH session, so you can log out.
- `-r` restarts pqsniff if it ever exits.
- `-o` keeps pqsniff's error messages in `pqsniff.err`.
- `-d /var/log/pqsniff` tells pqsniff to write one JSON log file per hour there.

Stop it with `pkill -F /var/run/pqsniff.pid`.

### Across reboots (OPNsense)

At boot, OPNsense runs every script in `/usr/local/etc/rc.syshook.d/start/`. Save the script
below as `/usr/local/etc/rc.syshook.d/start/90-pqsniff` and edit the settings at the top:

```sh
#!/bin/sh
# Start pqsniff at boot: one copy per interface, plus an hourly cleanup of old logs.
# Running this script again restarts everything, so it is also how you apply changes.

IFACES="igb1"              # interfaces to watch, space separated: "igb1 vlan0.10"
LOGS=/var/log/pqsniff      # logs go to $LOGS/<interface>/tls-YYYYmmdd-HH.jsonl
KEEP_DAYS=7                # delete logs older than this

# Stop a copy started earlier (if there is one) and wait until it is gone.
stop() {
	[ -f "$1" ] && pid=$(cat "$1") && kill "$pid" 2>/dev/null && pwait "$pid" 2>/dev/null
}

for i in $IFACES; do
	mkdir -p "$LOGS/$i"
	stop /var/run/pqsniff-$i.pid
	daemon -f -r -P /var/run/pqsniff-$i.pid -o "$LOGS/$i/pqsniff.err" \
		/usr/local/bin/pqsniff -i "$i" -d "$LOGS/$i" --no-promisc
done

# Once an hour, delete old logs. The sleep runs in the background so that stopping the loop
# (kill → trap) takes effect at once instead of after up to an hour.
stop /var/run/pqsniff-clean.pid
daemon -f -P /var/run/pqsniff-clean.pid /bin/sh -c '
	trap "kill \$p; exit" TERM
	while :; do
		find "'"$LOGS"'" -name "tls-*.jsonl" -mmin +'"$((KEEP_DAYS * 1440))"' -delete
		sleep 3600 & p=$!
		wait
	done'
```

Make it executable and start it right away, without rebooting:

```sh
chmod +x /usr/local/etc/rc.syshook.d/start/90-pqsniff
/usr/local/etc/rc.syshook.d/start/90-pqsniff
pgrep -lf pqsniff          # one pqsniff per interface, plus the cleanup loop
```

### Across reboots (pfSense)

pfSense has no folder like that. Install the **Shellcmd** package (*System → Package Manager*),
save the same script as `/usr/local/etc/pqsniff.sh`, `chmod +x` it, and add a Shellcmd entry
that runs it.

### Watching several interfaces

Put them all in `IFACES`, e.g. `IFACES="igb1 vlan0.10 vlan0.20"`. Each one gets its own pqsniff
and its own log folder. That matters because the log files are named only by the hour, so two
copies writing to one folder would mix their lines. The log lines don't say which interface
they came from; the folder name does. [[Monitoring multiple bridges]] has more on reading
several at once.

## 6. Read the logs

`--report` opens the same dashboard over the saved logs:

```sh
pqsniff --report /var/log/pqsniff/*/*.jsonl                  # everything
pqsniff --report -f '!pq' /var/log/pqsniff/igb1/*.jsonl      # only what isn't post-quantum yet
pqsniff --report /var/log/pqsniff/*/tls-20261215-*.jsonl     # one day
```

Piped into `less` or a file, it prints the report as plain text.

You don't have to do this on the firewall. Copy the logs and run the same command on your own
machine (pqsniff runs on Linux, macOS and FreeBSD):

```sh
scp -r root@192.168.1.1:/var/log/pqsniff ./firewall-logs
pqsniff --report firewall-logs/*/*.jsonl
```

The logs are plain JSON lines, one connection each, so `jq`, `grep` or a notebook work too.

## Troubleshooting

**The dashboard stays empty.** Make sure traffic really goes through that interface: browse from
a device on that LAN, not from the firewall itself. If you run an IPS in inline mode on the same
interface (Suricata in IPS mode, Zenarmor), it uses netmap and may take the packets before
pqsniff sees them. Try IDS mode, or watch a different interface.

**`not an Ethernet interface`**: you picked a PPPoE, VPN or loopback interface. Use the LAN card.

**`Permission denied … (run as root)`**: pqsniff opens `/dev/bpf`, which needs root.

**Something went wrong in the background.** Look in `/var/log/pqsniff/<interface>/pqsniff.err`.

**`/var/log` is a RAM disk.** OPNsense can keep `/var/log` in memory (*System → Settings →
Miscellaneous*). Then the logs vanish on reboot and share that memory, so lower `KEEP_DAYS` to 1.
A busy home network writes a few MB a day.

## Removing it

```sh
rm /usr/local/etc/rc.syshook.d/start/90-pqsniff     # on pfSense: remove the Shellcmd entry
for f in /var/run/pqsniff-*.pid; do pkill -F "$f"; done
rm -rf /usr/local/bin/pqsniff /var/log/pqsniff /var/run/pqsniff-*.pid
```

## Not on amd64?

Release binaries are amd64 only. For an ARM firewall, build pqsniff on a FreeBSD machine with
the same CPU type (`cargo install pqsniff`, or `cargo build --release` in a clone) and copy the
binary over.
