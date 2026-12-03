# Greyveil · 个人安全与隐私浏览器

Greyveil 是我维护的个人安全与隐私浏览器项目，基于 Camoufox 和 Firefox。本仓库负责浏览器源码、补丁和构建。开发目标是把个人账号的登录会话与日常浏览分开，减少第三方追踪以及浏览和登录数据的暴露。

## 我关心的隐私问题

- 为个人账号使用独立的浏览器配置文件，把 Cookie、站点存储和登录会话与日常浏览分开。
- 尽量减少向第三方共享登录时间、访问站点和可能关联到个人身份的浏览数据。
- 反馈问题时先移除密码、验证码、Cookie、会话令牌、账号标识和其他个人信息。

我登录的网站仍会接收完成认证所需的信息。独立配置文件的作用是隔离本地浏览数据，隐私效果还取决于网站及浏览器设置。

## 项目来源

本仓库是 [Camoufox](https://github.com/daijro/camoufox) 的个人 fork。浏览器基于 [Mozilla Firefox](https://www.mozilla.org/firefox/)。感谢上游维护者与贡献者。

## Building the browser

This repository is not the Firefox source. It fetches Firefox, copies in
[`browser/additions/`](browser/additions), applies
[`browser/patches/`](browser/patches) and builds. The build runs on Linux; the
Windows and macOS binaries are cross-compiled. WSL does not work.

```mermaid
flowchart TB
    subgraph IN["From this repository"]
        direction LR
        UP["upstream.sh<br/>Firefox version"]
        ADD["additions/ + settings/<br/>files copied in"]
        PAT["patches/<br/>diffs applied"]
    end

    S1["<b>1. make dir</b><br/>download Firefox, copy additions,<br/>apply every patch"]
    S2["<b>2. make bootstrap</b><br/>toolchains, once per machine"]
    S3["<b>3. make build</b><br/>./mach build"]
    S4["<b>4. make package-linux</b><br/>or package-macos, package-windows"]
    FONTS["font bundle + fontconfig"]
    OUT[("Release archive")]

    IN --> S1 --> S2 --> S3 --> S4 --> OUT
    FONTS --> S4

    classDef input fill:#ddf4ff,stroke:#0969da,color:#0a3069
    classDef step fill:#fff1e5,stroke:#bc4c00,color:#4a1c00
    classDef out fill:#dafbe1,stroke:#1a7f37,color:#0f3d1c
    class UP,ADD,PAT,FONTS input
    class S1,S2,S3,S4 step
    class OUT out
    style IN fill:none,stroke:#0969da,stroke-dasharray:4 3,color:#0969da
```

```bash
git clone --depth 1 https://github.com/grey0758/Greyveil.git
cd Greyveil/browser
make dir                        # fetch Firefox, copy additions, apply every patch
make bootstrap                  # one time: host packages and mach bootstrap
make build                      # ./mach build
make run                        # run the build
make package-linux arch=x86_64  # or package-macos / package-windows
```

`make help` lists every target. Install `ccache`. Every build is optimized as
stock Firefox's releases are, with Mozilla's PGO profile for the same Firefox
and cross-language LTO, and ccache cannot cache the LTO link, so an incremental
build still relinks libxul.

To build and package several targets in one go:

```bash
python3 multibuild.py --target linux windows macos --arch x86_64 arm64
```

| `multibuild.py` flag | Values |
|---|---|
| `--target` | `linux`, `windows`, `macos` (one or more) |
| `--arch` | `x86_64`, `arm64`, `i686` (one or more; `i686` builds Windows only) |
| `--bootstrap` | Bootstrap the build system first |
| `--clean` | Clean the build directory first |
| `--preflight` | Check that each target builds without building it: configure, the export tiers, and every patched source file (minutes, not hours) |

Artifacts are written to `browser/dist/`.

### With Docker

```bash
cd browser
docker build -t camoufox-builder .
docker run -v "$(pwd)/dist:/app/dist" camoufox-builder --target linux --arch x86_64
docker run -v "$(pwd)/dist:/app/dist" camoufox-builder --target windows --arch x86_64
```

The container takes the `multibuild.py` flags. Add
`-v "$HOME/.mozbuild":/root/.mozbuild:rw,z` to reuse the host's toolchains.

### Changing patches and running tests

| Task | Where |
|---|---|
| Write or edit a patch | [`AGENTS.md`](AGENTS.md#changing-a-patch) |
| Port patches to a new Firefox | [`docs/patch-upgrading-guide.md`](docs/patch-upgrading-guide.md) |
| Which suite to run for a change | [`AGENTS.md`](AGENTS.md#testing) |
| The CI pipeline and running any job locally | [`ci/README.md`](ci/README.md) |
| Contributing | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

## Licensing

| Part | Licence |
|---|---|
| The browser (`browser/`: patches, additions, settings, build system) | [MPL-2.0](LICENSE), the licence of the Firefox source it modifies |
| The `camoufox` release wrapper (`pyproject.toml`, `camoufox/`, `camoufox_pin/`, `npm/`) | MIT, like the driver it installs ([`camoufox/LICENSE`](camoufox/LICENSE), shipped in both packages); it adds no code to that driver |
| Python driver | MIT ([camoucore](https://github.com/CamouBrowser/camoucore/blob/main/python/LICENSE)) |
| TypeScript driver | MIT ([camoucore](https://github.com/CamouBrowser/camoucore/blob/main/typescript/LICENSE)); depends on [`camoucore`](https://github.com/CamouBrowser/camoucore) (MIT; carries a port of NumPy's pairwise summation, with its notice), [`fpgen-js`](https://www.npmjs.com/package/fpgen-js) (Apache-2.0) and [`python-random`](https://www.npmjs.com/package/python-random) |
