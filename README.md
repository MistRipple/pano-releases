# Pano

极致轻量、100% 纯 Rust 编写的 macOS 原生经典启动台（Launchpad）。

在 macOS 上找回最纯粹的经典启动台手感：点击程序坞（Dock）图标秒开全屏壁纸柔焦、120Hz 触控板丝滑翻页、自适应液态玻璃二级分组、iOS 风格长按晃动与双选项安全卸载——无 Electron、无 WebView、无多余后台挂件，单进程冷待机仅约 **11 MB**。

## 核心亮点

- **极致轻量化与单进程常驻**：约 1.2 MB 原生可执行文件，仅链接 6 个纯核心系统框架，无 `CoreImage`/`Metal` 显存飙升，无 `NSDockTilePlugIn` 额外进程；后台冷待机约 **11 MB**、5K 屏展开激活仅约 **35 MB**，零空闲唤醒、零网络遥测。
- **自适应液态玻璃二级分组**：原生接入 macOS 26+ `NSGlassEffectView`（旧版系统自动优雅回退），展开卡片随分组内应用行数自适应高度并自动避让顶部搜索框；超长分组支持 120Hz 纵向惯性滚动与边缘柔化遮罩。
- **丝滑整理与一键优化排版**：
  - 支持主网格与二级面板内联自适应重命名、120Hz 跨行平稳拖拽补位与合并新建文件夹；
  - 右键空白处或打开偏好设置即可使用「一键优化排版」（支持「仅紧凑整理」与「智能分类分组」双模式），自动保留快照并支持一键撤销恢复；
  - 支持一键导入 macOS 原版启动台布局及 JSON 备份导入/导出。
- **iOS 风格长按晃动与双选项安全卸载**：长按图标进入纯 GPU 晃动模式，点击第三方应用左上角 `×` 自动按需精确扫描关联残留，弹窗提供「仅删除应用」与「彻底卸载并清理数据」双选项，全部安全移入系统废纸篓，随时可还原。
- **即时中英文搜索**：任意界面直接键入即可实时搜索（支持中文名、英文名与首字母缩写如 `vsc`），原生支持中文输入法。

## 安装方式（macOS 13+ / Apple Silicon）

### 方式一：Homebrew 安装（推荐，Homebrew 7+）

```bash
# 1. 添加 Tap 并按最小权限仅信任 pano
brew tap MistRipple/tap
brew trust --cask mistripple/tap/pano

# 2. 安装 Pano
brew install --cask MistRipple/tap/pano

# 3. 移除隔离标记（当前为免费本地签名，未购买 Apple 公证证书）
xattr -dr com.apple.quarantine /Applications/Pano.app
```

安装完成后，将「应用程序」中的 **Pano** 拖入程序坞（Dock），点击即可一键呼出/收起启动台。

**升级：**
```bash
brew upgrade --cask pano && xattr -dr com.apple.quarantine /Applications/Pano.app
```

**卸载：**
```bash
# 卸载应用并停止后台自启项
brew uninstall --cask pano

# 若需同时清除本地布局与配置数据
brew uninstall --cask --zap pano
```

### 方式二：手动下载 DMG

前往 [Releases](https://github.com/MistRipple/pano-releases/releases/latest) 下载 `Pano-v*-arm64.dmg`，拖入「应用程序」后执行一次：
```bash
xattr -dr com.apple.quarantine /Applications/Pano.app
```

## 常用快捷键与交互

| 操作 | 快捷键 / 手势 |
| :--- | :--- |
| 呼出 / 收起启动台 | 点击程序坞（Dock）中的 Pano 图标 |
| 左右翻页 | 触控板双指左右轻扫、滚轮、`⌘←` / `⌘→`、`PageUp` / `PageDown` |
| 即时搜索 | 直接打字（支持中文、英文、首字母缩写） |
| 键盘导航与启动 | 方向键选中、`Return` 打开应用/分组 |
| 编辑分组名称 | 主网格单击分组标题，或展开二级面板后双击顶部标题 |
| 进入晃动与卸载模式 | 长按任意图标或分组约 0.5 秒（点击空白处或按 `Esc` 退出） |
| 一键优化排版 / 偏好设置 | 点击搜索框右侧齿轮，或在启动台空白处右键 |
| 退出当前状态 / 关闭启动台 | `Esc` 或点击空白背景 |

## 问题反馈与建议

欢迎直接在本仓库提交 [Issue](https://github.com/MistRipple/pano-releases/issues/new/choose) 反馈 Bug 或提出体验建议！
