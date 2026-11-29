# DeepSeek Harness Linux 桌面端（自用对齐方案 · b2 独立仓库版）

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）的 **Linux 桌面端对齐附加层**。让 Linux 桌面端与官方 Windows / macOS 版**行为一致**：官方发布新版 → 自动产出 Linux 包 → 本机弹出与官方同款升级提示 → 点「升级」原地更新（AppImage 二进制替换 + 自动重启，**全程无本地编译**）。

**本仓库不是 DeepSeek Harness 本体，也不改动上游代码**；它提供：① 一个可干净 `git apply` 的 **Linux 支持补丁**；② 一个**在本独立仓库里运行**的自动构建 + 发布 + 软件源流水线。**不需要任何 `deepseek-harness` fork。**上游为 MIT。

**不做分支**：单默认分支（`master`/`main`）。**README 在仓库根 `README.md`。**

## 开发者预览

DeepSeek Harness 处于 _开发者预览_ 阶段，正在快速迭代。**未来将出现破坏兼容性的变更。** 本方案跟随上游 `dsh-v*` 版本号、自动重建，但不对上游 API/格式的破坏性变化负责。运行本项目前请阅读上游[安全说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)；本方案不改变上游安全姿态，注意默认权限、网络可达性与 `$DSH_HOME` 凭证（见[已知限制](#已知限制与说明)）。

## 这是什么（b2：独立仓库，不要 fork）

官方桌面用 `electron-updater`（`checkForUpdates → 提示 → downloadUpdate → quitAndInstall`）；**AppImage 是 electron-updater 原生支持的更新格式**。唯一缺口：官方更新源只有 mac/win，没有 Linux 包。

本方案用**本仓库自己的 GitHub Actions**（不需要 fork 上游）：定时检查上游 `deepseek-ai/deepseek-harness` 最新 `dsh-v*` tag → **`actions/checkout` 上游该 tag 到临时目录** → `git apply patches/dsh-linux-desktop-support.patch` → 官方构建 + 打包 → **把 Linux 包发布到【本仓库】 Releases** 作为更新源/分发；可选把 deb/rpm 聚合成**带 GPG 签名 APT 源 / DNF 源**发布到**本仓库 GitHub Pages**。**上游只读，不向上游提交；不需要任何 `deepseek-harness` fork；不需要点 "Sync fork"。** 数据在 `$DSH_HOME`（默认 `~/.dsh`），**升级不触碰**。

```text
上游 dsh-v* tag ──每 4h 盯梢──▶ 本仓库 Actions：checkout 上游 + git apply 补丁 + 官方构建──▶ 本仓库 releases（更新源+分发）
                                                                                                          │
本机 Linux AppImage ◀── electron-updater ◀─────────────────────────────────────────────────────────────┘
本机 apt / dnf ◀─────── 可选：APT/DNF 软件源 → 本仓库 GitHub Pages（GPG 签名）──────────────────────────┘
```

## 与官方 Windows / macOS 的一致性

同一版本号（取自上游 `dsh-v*`，与官方桌面版一致）；同一更新体验与通道（`nightly-linux.yml` + `stable-linux.yml`，AppImage 增量 `blockMapSize` 内嵌）；AppImage 原地替换 + 自动重启；同一数据位置 `$DSH_HOME`；同一品牌（`build:official`，官方 "DeepSeek Harness" 名称/图标，可执行名 `DeepSeek Harness`，包名 `deepseek-harness`，`dsh://`）。

## 功能

- `schedule` 每 4 小时 + `workflow_dispatch`；已发布则跳过、`force` 重建覆盖；`formats` 可选 `AppImage,deb,rpm`/`AppImage,deb`/`AppImage`/`deb`/`rpm`（定时恒 `AppImage,deb,rpm`；rpm 由 prepackaged 二遍产出）。
- 三种包 + 两种升级路径；应用内升级仅 AppImage。
- **软件源（可选）**：GPG 签名 APT + createrepo_c DNF + 落地页，发到 `https://<你>.github.io/dsh-linux-desktop/`；`sudo apt upgrade` / `sudo dnf upgrade`。不配密钥**优雅跳过**。
- 纯 CI 构建，**安装包下载者不跑任何代码**；安装包预先构建，无需 fork、无需本地构建。

## 快速上手（一次性）

1. **本仓库就是它**；不用 fork `deepseek-ai/deepseek-harness`。
2. 启用 **Actions**；`permissions` 已 `contents:write / pages:write / id-token:write`。
3. **启用 GitHub Pages**：Settings→Pages→Source=**GitHub Actions**（`build_type=workflow`）。
4. （可选软件源）加 Secrets `APT_GPG_PRIVATE_KEY`（专用 RSA 私钥全文）+ `APT_GPG_PASSPHRASE`（空）。
5. Actions → **linux-desktop** → *Run workflow*（或等定时）。成功后本仓库 Releases 出 `dsh-v<版本>` + `nightly/stable-linux.yml` + 三种包；Pages 出软件源。

## 安装包下载者（不跑代码）

系统级 vs 用户级见下。**只有 C 是纯用户级；A/B/D 系统级（sudo）；但数据都在用户级 `~/.dsh`。**

```sh
# A · APT 软件源（系统级）
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://<你>.github.io/dsh-linux-desktop/dsh-repo.asc | sudo gpg --dearmor -o /etc/apt/keyrings/dsh-repo.gpg
echo "deb [signed-by=/etc/apt/keyrings/dsh-repo.gpg arch=amd64] https://<你>.github.io/dsh-linux-desktop/apt stable main" | sudo tee /etc/apt/sources.list.d/dsh-repo.list
sudo apt update && sudo apt install deepseek-harness        # 升级 sudo apt update && sudo apt upgrade

# B · DNF 软件源（系统级）
curl -fsSL https://<你>.github.io/dsh-linux-desktop/rpm/deepseek-harness.repo | sudo tee /etc/yum.repos.d/deepseek-harness.repo
sudo dnf install deepseek-harness                            # 升级 sudo dnf upgrade

# C · AppImage（纯用户级，免安装）：下载 *.AppImage → chmod +x → 运行；应用内点升级；无需 sudo；删文件卸载
# D · 直接安装包（系统级，不加源）：sudo apt install ./xxx.deb / sudo dnf install ./xxx.rpm
```

更新元数据只让 **AppImage** 应用内升级；deb/rpm 走 `apt`/`dnf`/软件源。系统级安装要管理员，**不要求用 root 跑应用**。

## 文件清单

| 文件 | 用途 |
|---|---|
| `patches/dsh-linux-desktop-support.patch` | Linux 支持补丁（19 文件 / 771 行；`git apply --check` 对上游 master 验证可干净应用；应用到上游 `dsh-v*` tag 的临时 checkout） |
| `.github/workflows/linux-desktop.yml` | 独立仓库流水线（schedule + `workflow_dispatch`；16 步；不需要 fork） |
| `README.md` | 本介绍（仓库根，不做分支） |

## 工作原理

`actions/checkout` 本仓库（取补丁）→ `git ls-remote` 查上游最新 `dsh-v*`（tab 分隔 + `sort -V`）→ `actions/checkout repository=deepseek-ai/deepseek-harness ref=<tag> path=upstream fetch-depth=1` → `git apply` 补丁 → `pnpm install` + `build:official` → 主打包 `package:linux:x64`（`AppImage,deb` + `DSH_DESKTOP_LINUX_UPDATE_URL=…releases/latest/download` + `nightly`，恒剔除 rpm）→ rpm `--prepackaged` 二遍（`-c.productName=deepseek-harness`，独立输出目录，移回产物目录）→ 元数据（探测 `latest/nightly-linux.yml`，不自我复制，`nightly==stable`）→ `gh release create/upload --repo <本仓库> --target <本仓库默认分支>` → 软件源 + Pages。**不改上游，不需要 fork。**

## 本地手动构建（不依赖本仓库 CI；仍不改上游）

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git && cd deepseek-harness
git checkout dsh-v<版本>
git apply /path/to/dsh-linux-desktop/patches/dsh-linux-desktop-support.patch
corepack enable && pnpm install --frozen-lockfile
pnpm run build:official --serial
pnpm --dir apps/desktop run package:linux:x64 --unsigned
```

（需 `Node ^24.22.3 || >=26.13.1` + `pnpm 11`；CI 自带，本地手动才需要。）

## 安装级别（系统级 vs 用户级）

- **A/B（软件源）+ `sudo`：系统级**；源/公钥 `/etc/apt/...`、`/etc/yum.repos.d/...`；程序系统目录（如 `/opt/<名称>`）；升级要管理员。**数据仍每用户 `~/.dsh`**。
- **D 直接包 + sudo：系统级**（单次，不留自动源）。
- **C AppImage：纯用户级**；不写系统、不要 root、删文件卸载；数据用户级。
- 无论哪种，**不要求用 root 运行应用**。

## 已知限制与说明

x64 专用；Landlock 平台包缺失则跳过；Computer Use 无 Linux 驱动；`dsh` 命令上游仅 mac/win（可对 AppImage 内 `runtime/cli/dsh` 建软链）；rpm 元数据不签名（`gpgcheck=0`）；APT 源需 `APT_GPG_PRIVATE_KEY`；版本 `0.2.3-alpha.3`→apt `0.2.3~alpha.3`；上游默认权限 workspace-write + 未审计，见上游 `SAFETY.md`；**对外分发需改名/品牌合规**（见上游 `BRAND_GUIDELINES.md`）。b2 独立仓库，仍需保证 `git apply` 对最新上游 `dsh-v*` 的补丁兼容。

## 卸载 / 回退

`sudo apt purge deepseek-harness` / `sudo dnf remove deepseek-harness` / 删 AppImage；移除软件源文件 + 公钥；数据 `~/.dsh` 保留，`rm -rf ~/.dsh` 彻底清；Actions 里 disable `linux-desktop` 停止自动跟进。无需 root 运行应用本身。

## 贡献与上游

本项目是对 **deepseek-ai/deepseek-harness** 的附加层；上游相关请走上游渠道（Discussions、`dsh-plugin`、Discord，见上游 README）；本补丁/流水线问题在本仓库提交；遵循上游 `CONTRIBUTING.md`/`AGENTS.md`。

## 引用

上游：`@misc{deepseek-harness2026, title={DeepSeek Harness: Everything is a Plugin}, author={DeepSeek-AI}, year={2026}, publisher={GitHub}, howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}}}`。设计见 [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)；底座 [Cordis](https://github.com/cordiverse/cordis)。

## 许可证

上游 [MIT](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE)（Copyright (c) 2026 DeepSeek）；本附加层同样 MIT；保留版权声明；第三方见上游 `THIRD_PARTY_NOTICES.md`。
