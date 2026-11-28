# MarkText Native for Windows

Native Windows x64 builds of [MarkText](https://github.com/marktext/marktext),
compiled from MarkText's unchanged source with
[NativeBoat](https://github.com/XTSoftwareLabs/nativeboat). The
executable runs without Chromium, WebView2 or Node.js.

Download a build from the [releases](../../releases) page.

## Compared with the Electron build

MarkText v0.20.0.3 native release, built with NativeBoat v0.1.0-alpha.7,
against the official Electron build (`marktext-win-x64-0.20.0`):

| Metric | Electron | Native | Change |
|---|---:|---:|---:|
| Download (ZIP) | 166.0 MB | 92.9 MB | 44% smaller |
| Installed folder | 458.7 MB | 290.1 MB | 37% smaller |
| Files on disk | 108 | 27 | 75% fewer |
| Time to window | 691 ms | 138 ms | 5.0× faster |
| Time to open a document | 1,293 ms | 865 ms | 33% faster |
| CPU time to start | 1.77 s | 0.89 s | 50% less |
| CPU when idle | 0.04% | 0.00% | 100% less |
| Processes | 5 | 1 | 80% fewer |
| Memory (working set) | 453.9 MB | 295.3 MB | 35% less |
| Memory (private bytes) | 259.5 MB | 208.4 MB | 20% less |
| Threads | 106 | 8 | 92% fewer |
| Handles | 2,118 | 312 | 85% fewer |

Measured by the [Compare with Electron](.github/workflows/compare.yml)
workflow in the release's
[build](https://github.com/XTSoftwareLabs/marktext-native-win/actions/runs/46112135132),
on a GitHub-hosted runner with Windows Server 2025, an AMD EPYC 7763 (4
logical processors) and 16 GB of RAM, opening a short Markdown file. Each
figure is the median of three runs, after one warm-up run per build. Memory,
threads and handles are summed over all of the app's processes, 15 seconds
after the document opened; idle CPU is averaged over the next 10 seconds.
Sizes are in MiB. Timings vary between runners, so compare the two builds
with each other rather than with figures from another run.

## How it is built

The [Build native MarkText](.github/workflows/build.yml) workflow:

1. checks out a MarkText tag (default `v0.20.0`) from `marktext/marktext`,
2. sets up Node.js and pnpm, which NativeBoat uses to install the project's
   dependencies,
3. compiles `packages/desktop` with the
   [NativeBoat Build action](https://github.com/marketplace/actions/nativeboat-build) (`@v1.0.1`),
4. uploads a ZIP of the full output folder and its `SHA256SUMS.txt` as a
   workflow artifact. The executable needs the other files in that folder, so
   it is not published on its own,
5. measures that build against the official Electron build with the
   [Compare with Electron](.github/workflows/compare.yml) workflow, which
   writes the table above, for the runner it ran on, to the run's summary
   and its `electron-comparison` artifact. Run that workflow by hand to
   measure a published release.

The [Release native MarkText](.github/workflows/release.yml) workflow runs that
build and publishes it as a new release. Each release is tagged with the
MarkText tag plus a build number (`v0.20.0.1`, `v0.20.0.2`, ...), so a rebuild,
for example with a newer NativeBoat, never replaces an earlier release.
