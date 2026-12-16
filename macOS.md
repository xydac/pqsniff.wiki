pqsniff captures live on macOS since 0.3.0. A Mac on Wi-Fi sees only its own connections, so this
is mostly for checking your own apps and browsers, or for a Mac wired to a switch mirror (SPAN)
port.

## Install

With Rust: `cargo install pqsniff`. Or a release binary (Apple silicon: `aarch64-apple-darwin`,
Intel: `x86_64-apple-darwin`):

```sh
T=aarch64-apple-darwin
curl -LO https://github.com/xydac/pqsniff/releases/latest/download/pqsniff-$T
curl -LO https://github.com/xydac/pqsniff/releases/latest/download/SHA256SUMS
shasum -a 256 -c --ignore-missing SHA256SUMS && chmod +x pqsniff-$T && sudo mv pqsniff-$T /usr/local/bin/pqsniff
```

Downloaded with `curl` it runs as is. If you download it with a browser instead, macOS blocks the
unsigned binary; clear that with `xattr -d com.apple.quarantine pqsniff-$T`.

## Run

Capture needs root (`/dev/bpf*` belongs to root):

```sh
sudo pqsniff -i en0 --tui
```

`en0` is usually Wi-Fi on laptops and Ethernet on desktops; `networksetup -listallhardwareports`
shows which device is which. VPN (`utun*`) and loopback (`lo0`) interfaces aren't Ethernet, and
pqsniff refuses them: a connection inside a VPN is encrypted on `en0` anyway.

If Wireshark's ChmodBPF is installed, members of the `access_bpf` group can capture without
`sudo`.

## iPhone and iPad traffic

Connect the device by USB and run `rvictl -s <UDID>` (Xcode's tools; the UDID is in Finder or
`xcrun xctrace list devices`). That adds an `rvi0` interface with the device's traffic, but
its frames aren't Ethernet, so pqsniff can't read it yet. Apps in the iOS Simulator use the Mac's
own network, so `en0` sees them.
