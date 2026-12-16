Curious which of your Mac's apps and sites already use post-quantum key exchange? From 0.3.0 on,
pqsniff can watch your Mac's network traffic live.

One thing to know up front: a Mac on Wi-Fi only sees its **own** connections, not the rest of
your network. That's perfect for checking your browsers, apps and dev tools. To see every device,
run pqsniff on your router or firewall instead (see [[OPNsense and pfSense]]), or plug the Mac
into a switch's mirror (SPAN) port.

## Install

If you have Rust, this is the easiest:

```sh
cargo install pqsniff
```

Otherwise grab the release binary: `aarch64-apple-darwin` for Apple silicon (M1 and later),
`x86_64-apple-darwin` for Intel Macs.

```sh
T=aarch64-apple-darwin
curl -LO https://github.com/xydac/pqsniff/releases/latest/download/pqsniff-$T
curl -LO https://github.com/xydac/pqsniff/releases/latest/download/SHA256SUMS
shasum -a 256 -c --ignore-missing SHA256SUMS     # should print: pqsniff-aarch64-apple-darwin: OK
chmod +x pqsniff-$T
sudo mkdir -p /usr/local/bin
sudo mv pqsniff-$T /usr/local/bin/pqsniff
```

**macOS refuses to open it?** That only happens when the file was downloaded with a browser,
because the binary isn't signed. Files fetched with `curl` aren't flagged. To clear the flag: `xattr -d com.apple.quarantine /usr/local/bin/pqsniff`.

## Run it

```sh
sudo pqsniff -i en0 --tui
```

Then browse a bit, or try `curl https://cloudflare.com` and `ssh -T git@github.com` in another
terminal. Each connection shows up with the key exchange it used. `q` quits.

**Why `sudo`?** pqsniff reads packets through `/dev/bpf`, and macOS only lets root open it. If
you've installed Wireshark with its ChmodBPF helper, members of the `access_bpf` group can skip
`sudo`.

**Which interface?** `en0` is Wi-Fi on most laptops and Ethernet on most desktops.
`networksetup -listallhardwareports` shows which device is which.

**VPN on?** pqsniff can't read `utun*` (VPN) or `lo0` (loopback) interfaces, and it tells you so.
Traffic inside a VPN is encrypted on `en0` anyway, so turn the VPN off for a test run.

## Recording to a file

Write JSON lines instead of the dashboard, and look at them later:

```sh
sudo pqsniff -i en0 -o ~/pqsniff.jsonl -s 600      # 10 minutes
pqsniff --report ~/pqsniff.jsonl
```

## iPhone and iPad

The iOS Simulator uses your Mac's network, so pqsniff on `en0` already sees simulator apps.

For a real device you can mirror its traffic to the Mac over USB with `rvictl -s <UDID>` (part
of Xcode; `xcrun xctrace list devices` shows the UDID). That creates an `rvi0` interface, but its
packets aren't Ethernet frames, so pqsniff can't read it yet.
