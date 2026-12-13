# Pano

极致轻量、100% 纯 Rust 编写的 macOS 原生经典启动台（Launchpad）。

在 macOS 上找回最纯粹的经典启动台手感：点击程序坞（Dock）图标或轻甩屏幕触发角，秒开全屏壁纸柔焦、120Hz 触控板丝滑翻页、自适应液态玻璃二级分组、即时中英搜索与 iOS 风格长按安全卸载——无 Electron、无 WebView、无多余后台挂件，单进程静置 `0%` CPU、5K 预热常驻仅约 **36 MB**。

![Pano 经典全屏柔焦启动台与液态玻璃分组](screenshots/01-launchpad-overview.jpg)

## 核心亮点

- **单进程常驻**　Pano 在后台准备启动台和图标，通过程序坞图标或触发角唤起。
- **多显示器屏幕触发角**：支持「左上角 / 右上角 / 左下角 / 右下角」免点击呼出，**无需辅助功能或输入监控权限**；鼠标甩至任意屏幕角落即在该屏打开或跨屏切换，双屏拼接共享角自动 `140ms` 驻留防误触。
- **自适应液态玻璃二级分组**：原生接入 macOS 26+ `NSGlassEffectView`（旧版系统自动优雅回退），展开卡片随分组内应用行数自适应高度并避让顶部搜索框；超长分组支持 120Hz 纵向惯性滚动与边缘柔化遮罩。
- **丝滑拖拽整理与一键优化排版**：
  - 支持主网格与二级面板内联重命名、120Hz 跨行平稳补位、合并新建文件夹、从文件夹拖出自动收起并跨文件夹直拖，全程保持图标全局唯一；
  - 支持「一键优化排版」（「仅紧凑整理」/「智能分类分组」双模式）与一键撤销恢复，支持导入 macOS 原版启动台布局及 JSON 备份导入/导出。
- **iOS 风格长按晃动与双选项安全卸载**：长按图标进入纯 GPU 晃动模式，点击第三方应用左上角 `×` 按需精确扫描关联残留，提供「仅删除应用」与「彻底卸载并清理数据」双选项，全部安全移入系统废纸篓。

## 界面预览

### 自适应液态玻璃二级分组与丝滑拖拽

点击任意 3×3 液态玻璃文件夹即可流畅展开居中毛玻璃面板，高度随内容行数自适应并保留上方搜索框留白。支持在文件夹内直接拖拽排序、拖出卡片自动收起并落位主网格任意位置或直接拖进其他文件夹，松手前全程保持全局图标唯一。

![Pano 自适应液态玻璃二级分组](screenshots/02-liquid-glass-folder.jpg)

### 即时中英文与首字母缩写搜索

在启动台任意页面直接打字即可实时筛选应用，同时支持中文本地化名称、英文原名与首字母缩写（例如输入 `vsc` 快速定位 Visual Studio Code），原生兼容 macOS 中文输入法，配合方向键与 `Return` 全键盘秒开应用。

![Pano 即时中英文搜索与键盘选中](screenshots/03-instant-search.jpg)

### 极简原生偏好设置与多屏触发角

点击搜索框右侧齿轮或在空白处右键即可呼出原生毛玻璃偏好设置窗口：支持实时预览切换 `6×4 / 7×5 / 8×5 / 8×6` 网格密度、自由配置多屏触发角、一键优化排版与撤销、导入 macOS 原版启动台布局及备份还原。

![Pano 原生偏好设置与多屏触发角](screenshots/04-settings-and-hotcorner.jpg)

## 安装与升级

**macOS 13 及以上 · Apple Silicon 和 Intel**

[下载 Pano 0.1.15 通用安装包](https://github.com/MistRipple/pano-releases/releases/download/v0.1.15/Pano-v0.1.15-universal.dmg) · [版本说明与校验和](https://github.com/MistRipple/pano-releases/releases/tag/v0.1.15) · [查看最新版](https://github.com/MistRipple/pano-releases/releases/latest)

两种芯片共用一个 Universal 2 安装包，macOS 会自动选择原生版本。打开 DMG，将 `Pano.app` 拖入「应用程序」。从旧版 arm64 安装包首次升级时，请先退出应用，再使用新版 DMG 或 Homebrew。此版本使用 MistRipple 自签名，未经 Apple 公证。macOS 可能限制首次启动。

**使用 Homebrew 安装**

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/pano
brew install --cask mistripple/tap/pano
```

升级用 `brew upgrade --cask mistripple/tap/pano`，卸载用 `brew uninstall --cask mistripple/tap/pano`。

## 常用快捷键与交互

| 操作 | 快捷键 / 手势 |
| :--- | :--- |
| 呼出 / 收起启动台 | 点击程序坞（Dock）中的 Pano 图标，或将鼠标移至已开启的**屏幕触发角** |
| 左右翻页 | 触控板双指左右轻扫、滚轮、`⌘←` / `⌘→`、`PageUp` / `PageDown` |
| 即时搜索 | 直接打字（支持中文、英文、首字母缩写） |
| 键盘导航与启动 | 方向键选中、`Return` 打开应用/分组 |
| 编辑分组名称 | 主网格单击分组标题，或展开二级面板后双击顶部标题 |
| 拖出文件夹 / 跨文件夹移动 | 在二级面板内抓取应用拖离卡片范围，待自动收起后放置到主网格或其他分组 |
| 进入晃动与卸载模式 | 长按任意图标或分组约 0.5 秒（点击空白处或按 `Esc` 退出） |
| 一键优化排版 / 偏好设置 | 点击搜索框右侧齿轮，或在启动台空白处右键 |
| 退出当前状态 / 关闭启动台 | `Esc` 或点击空白背景 |

## 问题反馈与建议

欢迎直接在本仓库提交 [Issue](https://github.com/MistRipple/pano-releases/issues/new/choose) 反馈 Bug 或提出体验建议！

---

## English

Open the launchpad from the Dock or a hot corner, search for apps and organize them into folders.

### Installation

[Download Pano 0.1.15 for macOS](https://github.com/MistRipple/pano-releases/releases/download/v0.1.15/Pano-v0.1.15-universal.dmg) · [Release notes and checksums](https://github.com/MistRipple/pano-releases/releases/tag/v0.1.15) · [Latest release](https://github.com/MistRipple/pano-releases/releases/latest)

The Universal 2 DMG runs natively on Apple Silicon and Intel Macs with macOS 13 or later. Open the disk image and drag `Pano.app` to Applications. To upgrade from the arm64-only version, quit the app and use the new DMG or Homebrew. This release is self-signed by MistRipple and has not been notarized by Apple. macOS may restrict first launch.

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/pano
brew install --cask mistripple/tap/pano
```

To upgrade, run `brew upgrade --cask mistripple/tap/pano`. To uninstall, run `brew uninstall --cask mistripple/tap/pano`.
