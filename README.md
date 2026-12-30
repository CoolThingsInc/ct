# ct

Releases of a CoolThings product from the terminal: wait for a push to come out, see why it failed, read logs, release to prod.

## Install

```sh
mise settings set github.credential_command "gh auth token"  # once: this repository is private
mise use -g 'github:CoolThingsInc/ct[minimum_release_age=0s]'  # 0s: without the day mise waits before it takes a new release
ct login
```

`ct login` opens the browser. There you allow this computer to act as you, on all your products, for 30 days. On a computer that is not yours, put a token for one product into `CT_TOKEN` instead: `ct token create NAME` makes one.

To update: `mise upgrade github:CoolThingsInc/ct`.

## Use

| Command | What it does |
| --- | --- |
| `ct check` | Says what is wrong in `deploy.yaml`, before the push |
| `ct wait` | After the push, waits until the commit runs. If the release failed, it says why and shows the last lines of what did not start |
| `ct logs <service> --env stage` | The last lines a service wrote |
| `ct promote <commit>` | Releases the commit to prod |

`ct --help` lists the rest. With `--json` the answer is one object on stdout. The rules of `deploy.yaml` are at https://deploy.coolthings.fyi.

`ct` reaches the platform only inside the VPN. The programs are for macOS and for Linux with glibc.
