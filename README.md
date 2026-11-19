# Golioth Pi Gateway – Ubuntu Core 26 image

Builds an Ubuntu Core 26 (`arm64`) image for Raspberry Pi from the signed model assertion [`golioth-pi-gateway-core26.model`](http://golioth-pi-gateway-core26.model).

The model includes `snapd`, `core26`, `pi-kernel` (26/stable), `pi` gadget (26/stable), and two **optional** snaps: `console-conf` and `golioth-gateway`. Optional snaps are only included if requested with `--snap`.

## Prebuilt images

GitHub Actions ([`.github/workflows/build-image.yml`](.github/workflows/build-image.yml)) builds and xz-compresses the image:

- **Releases** – pushing a `v*` tag (e.g. `git tag v1.0.0 && git push origin v1.0.0`) publishes `golioth-pi-gateway-core26-<tag>.img.xz` plus a `.sha256` on the [Releases](../../releases) page.
- **Workflow artifacts** – every push to `main` / PR uploads the image as an artifact on the run (kept 14 days, GitHub login required).

To add another model, commit its `.model` file and add an entry to the workflow's `matrix.include`.

## 1\. Install ubuntu-image

```sh
sudo snap install ubuntu-image --classic
```

## 2\. Build the image

```sh
ubuntu-image snap golioth-pi-gateway-core26.model \
  --snap console-conf \
  --snap golioth-gateway \
  -O out/
```

This produces `out/pi.img` (named after the gadget volume). Optionally compress it:

```sh
xz -T0 out/pi.img
```

Notes:

- Building on an amd64 host is fine; snaps are fetched for `arm64` from the Store.  
- Drop `--snap console-conf` if you configure the device another way (e.g. cloud-init / system-user assertion); without it there is no first-boot console setup.

## 3\. Flash and boot

1. Flash to an SD card with Raspberry Pi Imager ("Use custom") or:

```sh
xzcat out/pi.img.xz | sudo dd of=/dev/sdX bs=32M status=progress conv=fsync
```

2. Insert into the Pi, attach network (and a screen/keyboard for console-conf), and power on. First boot takes a few minutes while the seed installs.  
3. Follow console-conf to configure networking and enter your Ubuntu One email (your account needs an SSH key at [https\://login.ubuntu.com](https://login.ubuntu.com)).  
4. SSH in using the address shown:

```sh
ssh <ubuntu-one-username>@<device-ip>
```

## 4\. Verify

```sh
snap model --assertion   # should show golioth-pi-gateway-core26
snap list                # golioth-gateway, pi, pi-kernel, core26, snapd
snap logs golioth-gateway
```

Then configure `golioth-gateway` for your Golioth project (see that snap's documentation, e.g. `snap get golioth-gateway`).

## License

Apache License 2.0 – see [LICENSE](LICENSE).
