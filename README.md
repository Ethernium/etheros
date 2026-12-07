# etherOS &nbsp; [![Build Status](https://github.com/Ethernium/etheros/actions/workflows/build.yml/badge.svg)](https://github.com/Ethernium/etheros/actions/workflows/build.yml)

A set of custom atomic Fedora images built with [BlueBuild](https://blue-build.org), signed with [cosign](https://github.com/sigstore/cosign), published to `ghcr.io`.

## Images

| Recipe | Image name | Based on |
|---|---|---|
| [`recipes/server.yml`](recipes/server.yml) | `etheros-server` | [uCore](https://github.com/ublue-os/ucore) (Fedora Server Atomic) |
| [`recipes/desktop-aorus.yml`](recipes/desktop-aorus.yml) | `etheros-desktop` | [Bluefin DX nvidia](https://github.com/ublue-os/bluefin) |
| [`recipes/iot.yml`](recipes/iot.yml) | `etheros-iot` | [uCore minimal](https://github.com/ublue-os/ucore) (Fedora CoreOS) |

`recipes/recipe.yml` is the upstream template recipe — kept for reference, not built by CI.

## Installation

> [!WARNING]
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:

  ```shell
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/ethernium/etheros:latest
  ```

- Reboot to complete the rebase:

  ```shell
  systemctl reboot
  ```

- Then rebase to the signed image, like so:

  ```shell
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/ethernium/etheros:latest
  ```

- Reboot again to complete the installation:

  ```shell
  systemctl reboot
  ```

The `latest` tag automatically points to the latest build. That build will still always use the Fedora version specified in the recipe, so you won't get accidentally updated to the next major version.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/ethernium/etheros
```

## ISO

If you're on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/learn/universal-blue/#fresh-install-from-an-iso). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.
