# Desktop Apps Scoop Bucket

A community-maintained [Scoop](https://scoop.sh/) bucket for Windows desktop apps (mostly new open-source and AI apps) that are not yet in official Scoop buckets.

## Usage

Install [Scoop](https://scoop.sh/) on Windows, then add this bucket:

```powershell
scoop bucket add desktop-apps https://github.com/RainbowMine/desktop-apps-bucket
```

If you previously added this bucket as `dev-tools` (or from `Dev-Tools-Scoop-Bucket`), switch to the new short name with `scoop bucket rm dev-tools` followed by the `scoop bucket add` command above. This does not uninstall already-installed apps.

Search for a package:

```powershell
scoop search open-design
scoop search buzz
scoop search openworker
scoop search cindy
scoop search open-generative-ai
scoop search ghost-downloader-3
```

Install packages using the bucket-qualified manifest name:

```powershell
scoop install desktop-apps/open-design
scoop install desktop-apps/buzz
scoop install desktop-apps/openworker
scoop install desktop-apps/cindy
scoop install desktop-apps/open-generative-ai
scoop install desktop-apps/ghost-downloader-3
```

Refresh bucket indexes, then update installed packages. **These two commands do different things — don't confuse them:**

- `scoop update` (no argument) runs `git pull` on every bucket, pulling the latest manifests from this repo. Run this **before installing a newly added package** so your local bucket index is current.
- `scoop update *` or `scoop update <app>` only upgrades already-installed apps and **never** fetches new manifests added to the bucket. If a brand-new package was just added upstream, this command alone will not make it installable.

```powershell
scoop update          # refresh bucket indexes (pulls new manifests) — run first
scoop update *        # upgrade all installed apps to their latest versions
```

Remove the bucket when it is no longer needed:

```powershell
scoop bucket rm desktop-apps
```

## Packages

All packages target Windows x64; `ghost-downloader-3` also provides a Windows arm64 build.

| Package | Project | Description |
| --- | --- | --- |
| `open-design` | [nexu-io/open-design](https://github.com/nexu-io/open-design) | Local-first desktop design app powered by coding agents. |
| `buzz` | [block/buzz](https://github.com/block/buzz) | Self-hostable workspace where humans and AI agents share the same rooms. |
| `openworker` | [andrewyng/openworker](https://github.com/andrewyng/openworker) | Open-source AI coworker that completes everyday tasks from the desktop. |
| `cindy` | [makecindy/cindy](https://github.com/makecindy/cindy) | Open-source AI agent that brings multiple harnesses, models and tools together locally. |
| `open-generative-ai` | [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | Open-source AI image, video, audio, and lip sync studio. |
| `ghost-downloader-3` | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | Cross-platform download manager supporting HTTP, BitTorrent, FTP, M3U8, MPEG-DASH and eD2k. |

Manifests track stable GitHub Releases and are refreshed automatically by GitHub Actions. A separate workflow also installs manifests on Windows to verify extraction, shims and shortcuts.

`orca` is available in the official Extras bucket as [`orca-ide`](https://github.com/ScoopInstaller/Extras/blob/master/bucket/orca-ide.json), so it is not duplicated here. If you installed orca from this bucket previously, switch with `scoop uninstall orca` followed by `scoop install extras/orca-ide` (`extras` is included with default Scoop installations; run `scoop bucket add extras` if you removed it).

## Contributing

Package requests and pull requests are welcome. Projects already available from an official Scoop bucket are not duplicated here. New manifests should reference a stable Windows release asset, include a verifiable hash, and document any archive layout needed by Scoop.

## License

This repository is licensed under the [MIT License](LICENSE).
