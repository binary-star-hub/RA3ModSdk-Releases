# RA3ModSdk-Rust Releases

Prebuilt cross-platform binaries (**CLI + native GPUI Desktop GUI**) for **RA3ModSdk-Rust** — a pure-Rust, zero-`unsafe`, cross-platform *Command & Conquer: Red Alert 3* (1.12) MODSDK compiler & authoring toolkit.

> 本仓库仅用于分发跨平台预编译发行包（**不含源码，亦不含任何原版游戏/SDK 版权素材**）。编译 Mod 时需自行准备原版 `RA3 MODSDK-X` 目录（含 `Schemas/`、`builtmods/`、`SageXml/`）。

---

## Latest Release: [`v0.4.0`](https://github.com/binary-star-hub/RA3ModSdk-Releases/releases/tag/v0.4.0)

### 平台下载对照（4 平台原生构建）

| 平台与架构 | CLI (`ra3-modsdk`) | 桌面 GUI (`ra3-modsdk-gui`) | 完整套件 |
|---|---|---|---|
| **Windows `x64`** | `ra3-modsdk-v0.4.0-x86_64-pc-windows-msvc.zip` | `ra3-modsdk-gui-v0.4.0-x86_64-pc-windows-msvc.zip` | `ra3-modsdk-suite-v0.4.0-x86_64-pc-windows-msvc.zip` |
| **macOS Apple Silicon (`arm64`)** | `ra3-modsdk-v0.4.0-aarch64-apple-darwin.tar.gz` | `ra3-modsdk-gui-v0.4.0-aarch64-apple-darwin.app.tar.gz` (`RA3ModSdk.app`) | — |
| **Linux `x86_64` (glibc)** | `ra3-modsdk-v0.4.0-x86_64-unknown-linux-gnu.tar.gz` | `ra3-modsdk-gui-v0.4.0-x86_64-unknown-linux-gnu.tar.gz` (含 `.desktop` + `.svg`) | — |
| **Linux `aarch64` (glibc / ARM64)** | `ra3-modsdk-v0.4.0-aarch64-unknown-linux-gnu.tar.gz` | `ra3-modsdk-gui-v0.4.0-aarch64-unknown-linux-gnu.tar.gz` (含 `.desktop` + `.svg`) | — |

所有归档均附带统一校验文件 `SHA256SUMS.txt`：

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing

# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

---

## Arch Linux (`x86_64` & `aarch64`) 安装

本仓库直接提供填好正式 SHA-256 校验和的 [`arch/PKGBUILD-bin`](./arch/PKGBUILD-bin)，原生支持 **Arch Linux (`x86_64`)** 与 **Arch Linux ARM (`aarch64`)**：

```bash
git clone https://github.com/binary-star-hub/RA3ModSdk-Releases.git
cd RA3ModSdk-Releases/arch
cp PKGBUILD-bin PKGBUILD
makepkg -si
```

**推荐运行期依赖（桌面 GUI）**：
- Vulkan 驱动：`vulkan-radeon` / `vulkan-intel` / `nvidia-utils` / `vulkan-panfrost` / `vulkan-broadcom`（或 `mesa` 软件回退）
- 文件选择器弹窗：`xdg-desktop-portal` 及桌面后端（如 `xdg-desktop-portal-gtk` / `-kde` / `-hyprland`）
- 中文字体：`noto-fonts-cjk`（界面同时支持右上角一键切换 `中文 / EN`）

---

## 快速上手（CLI）

```bash
# 1. 环境体检
ra3-modsdk doctor --sdk-root "/path/to/RA3 MODSDK-X"

# 2. 预检 Mod（重复 ID、15 字符 Mod 名限制、大小写冲突、Additional JSON/.fxo 校验）
ra3-modsdk lint --sdk-root "/path/to/RA3 MODSDK-X" --mod "/path/to/MyMod" --mod-name MyMod --mod-version 1.0

# 3. 编译并打包 BIG + SKUDEF（支持 ra3-modsdk.toml 与 newmodcompiler.json 项目配置）
ra3-modsdk build \
  --sdk-root "/path/to/RA3 MODSDK-X" \
  --mod "/path/to/MyMod" \
  --out "./out" \
  --mod-name MyMod \
  --mod-version 1.0 \
  --package-format big

# 4. 其它内置工具子命令（均支持 <subcmd> --help 与 --json）
ra3-modsdk inspect ./out/published/MyMod_1.0.big --check-collisions --check-forward-refs
ra3-modsdk unpack  ./out/published/MyMod_1.0.big --out ./unpacked
ra3-modsdk pack    ./unpacked --out ./repacked.big --check-collisions
ra3-modsdk strings compile mod.str --out gamestrings.csf
ra3-modsdk strings decompile gamestrings.csf --out mod_out.str
ra3-modsdk strings merge base.str patch.str --out merged.str
ra3-modsdk strings lint mod_zh.str mod_en.str
ra3-modsdk hash MyUnit --type GameObject
ra3-modsdk cache status --sdk-root "/path/to/RA3 MODSDK-X" --mod "/path/to/MyMod"
ra3-modsdk diff-oracle --actual ./out/published/MyMod_1.0.big --oracle ./golden/MyMod_1.0.big
```

### 桌面端 (`ra3-modsdk-gui`) 特性
- 原生 GPU 加速（GPUI：macOS Metal / Windows DirectX / Linux Wayland+X11 Vulkan），零 `.NET`、零黑框控制台；
- 多项目 Profile 管理，支持直接导入 `ra3-modsdk.toml` / `newmodcompiler.json`；
- 实时构建进度条、性能耗时热点面板、编译中防误关保护；
- 报错精确定位 `file:line:col` 与 `AssetType:AssetId`，支持一键复制、打开源码、在系统文件管理器中定位产物；
- 内置 `diff-oracle` 可视化对拍（逐流/逐资产/首差异字节 Hex 预览与报告导出）及中英双语切换。

---

## 说明 / Notes
- macOS 首次运行自签名 `RA3ModSdk.app` 时，如遇 Gatekeeper 提示，可在终端执行 `xattr -dr com.apple.quarantine RA3ModSdk.app` 后打开。
- 问题反馈请在本仓库提交 [Issues](https://github.com/binary-star-hub/RA3ModSdk-Releases/issues)。
