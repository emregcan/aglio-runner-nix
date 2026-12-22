# aglio-runner-nix

Custom Docker runner image extending `ghcr.io/aglio-xyz/aglio-runner:latest` with [Nix](https://nixos.org/) installed in single-user mode (`nix-command` and `flakes` enabled).

## Image

Published automatically to GitHub Container Registry via GitHub Actions on pushes to `main` (or manual dispatch):

```
ghcr.io/emregcan/aglio-runner-nix:latest
```

## Quick Start

Pull the image:

```bash
docker pull ghcr.io/emregcan/aglio-runner-nix:latest
```

Use it as the runner image in your Aglio project under **Project Settings → Workers → Runner image**.

## What's Inside

- Base image: `ghcr.io/aglio-xyz/aglio-runner:latest`
- Nix installed in single-user mode (`--no-daemon`) as `root`
- `/etc/nix/nix.conf` configured with `experimental-features = nix-command flakes`, `build-users-group =`, and `sandbox = false`
- `/root/.nix-profile/bin` added to `PATH`
- Default working directory `/workspace` and `CMD ["sleep", "infinity"]`

## Notes

- Make sure the GHCR package visibility is set to **Public** under **Package settings → Danger Zone → Change visibility** so Aglio workers can pull it without authentication.
- Do not bake secrets or tokens into this image.

## License

See [LICENSE](LICENSE).
