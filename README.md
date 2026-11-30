# DeepSeek Harness Linux 桌面端（dsh-linux-desktop）

**本仓库不是 DeepSeek Harness 本体，也不改动上游代码**；它提供：① 一个可干净 `git apply` 的 **Linux 支持补丁**；② 一个**在本独立仓库运行**、直接 checkout 上游并应用补丁的 **自动构建 + 发布 + 软件源流水线**（**不需要任何 `deepseek-harness` fork**）。上游 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 为 MIT。

官方发新版 `dsh-v*` → CI ≤4h 自动重建 Linux 包（**AppImage + deb + rpm**，版本号与官方一致）→ 发布到本仓库 Releases；可选带 GPG 签名 **APT / DNF 软件源**发布到本仓库 GitHub Pages。**不做分支**；**不改上游**；**安装包下载者不跑代码**。

## 安装（任选一行）

```sh
# 一键脚本（自动判 apt/dnf，系统级，需管理员；脚本见 install.sh，先看一眼更稳）
curl -fsSL https://raw.githubusercontent.com/Mlte0907/dsh-linux-desktop/master/install.sh | sudo bash

# APT 源（Ubuntu/Debian，系统级 + 后续 apt upgrade）
sudo mkdir -p /etc/apt/keyrings && curl -fsSL https://Mlte0907.github.io/dsh-linux-desktop/dsh-repo.asc | sudo gpg --dearmor -o /etc/apt/keyrings/dsh-repo.gpg && echo "deb [signed-by=/etc/apt/keyrings/dsh-repo.gpg arch=amd64] https://Mlte0907.github.io/dsh-linux-desktop/apt stable main" | sudo tee /etc/apt/sources.list.d/dsh-repo.list >/dev/null && sudo apt update && sudo apt install deepseek-harness

# DNF 源（Fedora/openSUSE，系统级 + 后续 dnf upgrade）
sudo dnf install -y --repofrompath=dsh,https://Mlte0907.github.io/dsh-linux-desktop/rpm deepseek-harness

# 直接装包（系统级，不加源）：从 Releases 下载后
sudo apt install ./deepseek-harness-<版本>-linux-amd64-unsigned.deb   # 或 sudo dnf install ./deepseek-harness-<版本>-linux-x86_64.rpm

# AppImage（纯用户级，免安装，应用内点升级）：下载 *.AppImage → chmod +x → 运行
```

**安装级别**：软件源 / 直接装包 = **系统级**（sudo，但不要求用 root 跑应用）；AppImage = **纯用户级**；**应用数据都在每用户 `~/.dsh`，不丢**。**菜单图标、应用图标随包自动装；是否出现在"桌面"不自动**（包不放 `~/Desktop` 快捷方式，看应用菜单）。**中文菜单**：应用设置/系统语言选 **中文（zh-CN）**，菜单显示「应用 / 编辑 / …」。

## 升级

```sh
sudo apt update && sudo apt upgrade     # apt 源 / .deb
sudo dnf upgrade                         # dnf 源 / .rpm
# AppImage / deb / rpm：也可在应用内点升级（deb 走 pkexec+dpkg，rpm 走 pkexec+dnf）
```

## 卸载

```sh
sudo apt purge deepseek-harness          # 或 sudo dnf remove deepseek-harness；AppImage 删文件
sudo rm -f /etc/apt/sources.list.d/dsh-repo.list /etc/apt/keyrings/dsh-repo.gpg /etc/yum.repos.d/deepseek-harness.repo
rm -rf ~/.dsh                            # 可选：清数据（否则保留）
```

## 文件

- `patches/dsh-linux-desktop-support.patch` — Linux 支持补丁（19 文件 / 771 行；`git apply` 可干净应用到上游 `dsh-v*` tag）
- `.github/workflows/linux-desktop.yml` — 独立仓库流水线（schedule + 手动；checkout 上游 + apply 补丁 + 构建 + 发布 + 软件源）
- `install.sh` — 一键安装脚本
- `README.md` — 本介绍

## 许可证

上游 MIT（Copyright (c) 2026 DeepSeek）；本附加层同样 MIT。
