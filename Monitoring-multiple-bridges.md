Many routers have more than one LAN bridge: a main LAN, a guest network, sometimes an IoT
network. On a GL.iNet router (Flint 2 and others) these are usually `br-lan` (192.168.8.x) and
`br-guest` (192.168.9.x). This page shows how to log all of them and then look at everything in
one report.

## How it works

- One `pqsniff` process watches one interface, so you run one per bridge.
- Give each bridge **its own log directory**. With `-d`, file names are only
  `tls-YYYYmmdd-HH.jsonl`, so two processes writing to one directory would share files.
- The JSON lines don't record which bridge they came from. The directory name tells you, and
  so does the client IP (each bridge has its own subnet).
- `--report` takes any number of files, so a single report can cover all bridges.

## 1. Find your bridges

```sh
ls /sys/class/net | grep '^br-'
```

Bridge names vary. GL.iNet's firmware uses `br-lan` and `br-guest`, but plain OpenWrt with
custom networks may have none of those (one Flint 2 on OpenWrt 25.12 had `br-everest`,
`br-denali`, `br-alps` and `br-alaska`). The examples below use `br-lan br-guest`, so
substitute the names this command prints.

## 2. Install the binary

Put it in `/usr/bin`, **not** `/tmp/pqsniff`: that path is used for the log directory below.

```sh
wget -O /usr/bin/pqsniff https://github.com/xydac/pqsniff/releases/latest/download/pqsniff-aarch64-unknown-linux-musl
chmod +x /usr/bin/pqsniff
```

Pick the file for your CPU (`uname -m`) from the
[latest release](https://github.com/xydac/pqsniff/releases/latest). The Flint 2 is `aarch64`.

## 3a. Quick try: log for a while from the shell

```sh
for br in br-lan br-guest; do
  mkdir -p /tmp/pqsniff/$br
  setsid pqsniff -i $br -d /tmp/pqsniff/$br --no-promisc -s 3600 </dev/null >/dev/null 2>&1 &
done
ps w | grep '[p]qsniff'      # one line per bridge
```

`-s 3600` stops each process after an hour. Leave it out to run until you `killall pqsniff`.

`setsid` keeps the captures running after you log out of SSH. A plain `&` can end them
when the session closes. OpenWrt's BusyBox has no `nohup`, and `start-stop-daemon` won't start a
second copy of the same binary ("already running"), so it would watch only the first bridge.

## 3b. Permanent: one service, one instance per bridge

Save this as `/etc/init.d/pqsniff` and set `BRIDGES` to your bridge names:

```sh
#!/bin/sh /etc/rc.common
# /etc/init.d/pqsniff: one pqsniff per bridge, logs in /tmp/pqsniff/<bridge>/
START=99
USE_PROCD=1

BRIDGES="br-lan br-guest"

start_service() {
	for br in $BRIDGES; do
		[ -d "/sys/class/net/$br" ] || continue
		mkdir -p "/tmp/pqsniff/$br"
		procd_open_instance "$br"
		procd_set_param command /usr/bin/pqsniff -i "$br" -d "/tmp/pqsniff/$br" --no-promisc
		procd_set_param env TZ="$(cat /etc/TZ 2>/dev/null)"
		procd_set_param respawn 3600 10 0
		procd_close_instance
	done
}
```

```sh
chmod +x /etc/init.d/pqsniff
/etc/init.d/pqsniff enable
/etc/init.d/pqsniff start
ps w | grep '[p]qsniff'      # one line per bridge
```

A bridge that doesn't exist (for example, guest Wi-Fi switched off) is skipped.

`/tmp` is RAM, so nothing is written to flash. To keep two days of logs, add a cleanup job:

```sh
echo '7 * * * * find /tmp/pqsniff -name "tls-*.jsonl" -mmin +2880 -exec rm -f {} \;' >> /etc/crontabs/root
/etc/init.d/cron restart
```

## 4. One report over all bridges

On the router:

```sh
pqsniff --report /tmp/pqsniff/*/*.jsonl
```

This opens the dashboard: overview, devices, servers, SSH and problems, across every bridge.
Switch tabs with `1`–`6`, the arrow keys or `Tab`. Press `/` to filter and `q` to quit. Piped
(`| less`), it prints the same report as plain text.

Narrow it down:

```sh
pqsniff --report /tmp/pqsniff/br-guest/*.jsonl                 # one bridge
pqsniff --report -f 192.168.9. /tmp/pqsniff/*/*.jsonl          # by subnet (guest on GL.iNet)
pqsniff --report -f '!pq' /tmp/pqsniff/*/*.jsonl               # only connections that aren't post-quantum
pqsniff --report /tmp/pqsniff/*/tls-20261214-*.jsonl           # one day
```

### Or look at them on your computer

`--report` runs on Linux, macOS and Windows. Copy the logs over and install pqsniff with
`cargo install pqsniff` (or use a release binary):

```sh
scp -O -r root@192.168.8.1:/tmp/pqsniff ./router-logs
pqsniff --report router-logs/*/*.jsonl
```

## Notes

- Traffic between two of your own bridges (say LAN → IoT) passes through both, so it is
  logged twice and counted twice in a combined report. Internet traffic goes through one
  bridge only and is counted once.
- The dashboard holds the newest 100,000 connections and drops older ones. For a longer
  period, report on fewer files (one day or one bridge at a time).
- To watch one bridge live instead, use `pqsniff -i br-guest --tui --no-promisc`.
