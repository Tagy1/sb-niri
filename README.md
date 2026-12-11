# Very much not usable yet, there's no niri configuration, merely just required packages

# sb-niri &nbsp; [![bluebuild build badge](https://github.com/tagy1/sb-niri/actions/workflows/build.yml/badge.svg)](https://github.com/tagy1/sb-niri/actions/workflows/build.yml)

# My personal secureblue image with Noctalia shell and niri




## Installation


> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build:
> If you are already running secureblue [trust the image first](https://secureblue.dev/faq#container-policy)
```
# Allow editing container policy
run0 -i cp /usr/share/containers/policy.json /etc/containers/policy.json
```
```
# Trust the image
run0 -i podman image trust set --signature-policy /etc/containers/policy.json \
    -t accept ghcr.io/tagy1/sb-niri
```

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  bootc switch ghcr.io/tagy1/sb-niri:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  bootc switch --enforce-container-sigpolicy ghcr.io/tagy1/sb-niri:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

The `latest` tag will automatically point to the latest build. That build will still always use the Fedora version specified in `recipe.yml`, so you won't get accidentally updated to the next major version.


These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/tagy1/sb-niri
```
