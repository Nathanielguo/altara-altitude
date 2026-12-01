<p align="center"><img src="Altara/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="96" alt="岚标 · Altara app icon"></p>

<h1 align="center">岚标 · Altara</h1>

<p align="center"><strong>在此刻，读懂所在的高度。</strong></p>
<p align="center">Altitude, coordinates and pressure — presented with their source and accuracy.</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-26.0%2B-202B3A?style=flat-square" alt="iOS: 26.0+">
  <img src="https://img.shields.io/badge/UI-SwiftUI-087EA4?style=flat-square" alt="UI: SwiftUI">
  <img src="https://img.shields.io/badge/IPA-unsigned-A66321?style=flat-square" alt="IPA: unsigned">
  <img src="https://img.shields.io/badge/license-MIT-52616B?style=flat-square" alt="license: MIT">
</p>

<p align="center">
  <a href="#preview">界面与流程</a> · <a href="#features">功能</a> · <a href="#download">下载安装</a> · <a href="#development">开发</a> · <a href="#privacy">隐私</a> · <a href="https://github.com/Nathanielguo/altara-altitude/issues">反馈问题</a>
</p>

## 产品概览

岚标把当前位置、海拔、设备气压与本次观测轨迹放在一个安静、清晰的原生界面里。它优先呈现设备实际提供的读数、数据来源、观测时间与精度；设备无法提供有效海拔时，明确显示不可用状态，不以零值、地图地形或未经校准的气压估算补齐。

项目采用 SwiftUI 与 Apple 系统框架实现，支持 iPhone 和 iPad 自适应布局。核心观测无需账号或自建服务；收藏地点保存在设备本地。地图底图由 MapKit 加载，使用地图时需要网络。

<a id="preview"></a>

## 页面预览

<table>
  <tr>
    <th align="center">iPhone · 纵向观测页</th>
    <th align="center">iPad · 自适应工作区</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/iphone-home.jpg" alt="岚标 iPhone 观测页模拟器截图；坐标已遮蔽" width="230" /></td>
    <td align="center"><img src="docs/images/ipad-home.jpg" alt="岚标 iPad 观测页模拟器截图；坐标已遮蔽" width="510" /></td>
  </tr>
</table>

> 页面图来自模拟器运行画面。截图展示“位置已获取、有效海拔暂不可用”的真实界面状态；经纬度已在发布副本中遮蔽。装饰山景仅用于视觉表达，不代表当前位置地形。

<a id="features"></a>

## 功能

| 模块 | 能力 | 数据边界 |
| --- | --- | --- |
| 现场观测 | 同屏显示海拔、坐标、水平精度、数据来源与观测时间 | 海拔仅在系统返回有效垂直精度时显示；无效值显示占位 |
| 气压与相对高度 | 读取设备气压计并展示气压和本次相对高度 | 设备不支持或数据不可用时如实隐藏；相对高度不等于绝对海拔 |
| 本次轨迹 | 前台观测期间绘制海拔变化 | 最多保留 240 个有效采样点；不是全天记录，也不代表累计爬升 |
| 地点收藏 | 地图选点、名称与备注、观测快照、复制坐标及系统分享 | 收藏保存在当前设备，不提供账号同步 |
| 小组件 | 桌面与锁屏小组件，展示最近的有效读数 | WidgetKit 按系统策略刷新，不承诺连续或按秒更新 |
| 实时活动 | 前台观测时向锁屏与灵动岛呈现最近读数 | 不是后台持续定位；旧读数会按时间标记 |
| iPad 布局 | 宽屏分栏与系统侧栏，沿用原生交互 | 页面随系统尺寸类别与窗口宽度调整 |

<a id="download"></a>

## 下载与安装

**[下载 IPA](https://github.com/Nathanielguo/altara-altitude/releases/download/ipa-20261201-v0.2.0-build3/Altara-0.2.0-build3-unsigned.ipa)** · [版本说明与校验文件](https://github.com/Nathanielguo/altara-altitude/releases/tag/ipa-20261201-v0.2.0-build3) · [全部版本](https://github.com/Nathanielguo/altara-altitude/releases)

| 版本 | 最低系统 | 分发方式 |
| --- | --- | --- |
| 0.2.0 · Build 3 | iOS / iPadOS 26.0+ | 未签名预发布包 |

1. 从同一 Release 下载 IPA 与 `SHA256SUMS.txt`，在下载目录执行 `shasum -a 256 -c SHA256SUMS.txt` 核对文件。
2. 使用自己的有效证书和描述文件重新签名，再按签名工具的流程安装。
3. 保留项目要求的能力；含小组件时，需要同时签名主 App 与扩展。

IPA 无法直接安装。签名能力和有效期取决于自己的 Apple 开发团队；覆盖安装还需要与原应用兼容的签名身份，操作前请保留重要数据。

2026-12-01 的安装包已通过 iPhoneOS Release 构建、包结构与下载 SHA-256 校验；本次未进行真机安装或完整硬件验收。

Release 附带 `signing-entitlements.zip`，供签名时参考；HealthKit、App Groups 等能力还需描述文件支持。

App 与 `AltaraWidgets` 扩展需使用匹配的 App Group；小组件与实时活动显示最近快照，刷新频率由系统决定。

<a id="privacy"></a>

## 隐私与数据

核心观测无需账号或自建服务器，收藏与最近快照保存在本机及 App Group。地图由 MapKit 提供，需要网络。定位权限用于当前观测；README 截图采用坐标已遮蔽的发布副本。

## 数据与设备限制

- 海拔是否可用取决于系统定位结果和设备能力。Wi‑Fi 版 iPad、室内环境或信号条件较差时，系统可能只返回坐标。
- 精度是系统估计值，不是固定误差保证；定位轨迹可能受环境和设备误差影响。
- 气压计数据为设备传感器读数。没有校准基准时，不将其转换为绝对海拔。
- 小组件刷新由系统调度；后台和锁屏的更新频率不由应用保证。
- 地图内容需要网络；收藏和最近观测快照使用本地持久化及 App Group 共享容器。
- 本项目没有体验模式或样例读数开关，界面不会把示例数据作为测量值展示。

<a id="development"></a>

## 开始使用

### 环境要求

- Xcode 26 或更新版本
- iOS / iPadOS 26.0 或更新版本
- Swift 5 语言模式

2026-12-01 安装包使用 Xcode 26.3 构建。源代码不包含签名证书或描述文件；真机安装需要在 Xcode 中选择自己的开发团队，并为应用与 Widget 扩展配置匹配的 App Group 权限。

### 在 Xcode 中运行

```sh
git clone https://github.com/Nathanielguo/altara-altitude.git
cd altara-altitude
open Altara.xcodeproj
```

1. 打开 `Altara.xcodeproj`。
2. 选择共享 Scheme `Altara`。
3. 选择 iPhone 或 iPad 模拟器并运行。
4. 首次定位时按系统提示授权；有效海拔和气压读数取决于模拟器或设备实际提供的数据。

### 命令行构建

```sh
xcodebuild \
  -project Altara.xcodeproj \
  -scheme Altara \
  -configuration Release \
  -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  -derivedDataPath /tmp/altara-derived-data \
  CODE_SIGNING_ALLOWED=NO \
  build
```

此命令构建未签名的 iOS 设备目标产物，不会生成可直接安装的签名 IPA。

### 核心逻辑检查

`Tests/AltitudeLogicTests.swift` 是 Foundation-only 的独立检查入口，覆盖单位转换、坐标格式与范围、缺失/非有限数值、精度校验、读数新鲜度和快照编码兼容性：

```sh
swiftc \
  -parse-as-library \
  -module-cache-path /tmp/altara-swift-cache \
  Shared/AltitudeData.swift \
  Tests/AltitudeLogicTests.swift \
  -o /tmp/altara-logic-tests
/tmp/altara-logic-tests
```

<details>
<summary><strong>技术设计与项目结构</strong></summary>

## 技术设计

- **界面：** SwiftUI、原生系统控件与自适应布局。
- **观测：** Core Location 提供位置、坐标、水平/垂直精度及时间；Core Motion 提供设备支持时的气压和相对高度。
- **地图：** MapKit 用于地点选择与系统地图跳转。
- **共享与系统表面：** App Group 在应用和 WidgetKit 扩展间共享最近快照；WidgetKit 和 ActivityKit 分别呈现小组件与实时活动。
- **数据原则：** 不从气压推导未经校准的绝对海拔；位置时间只随新的有效定位更新；过期数据保留原时间，不伪装成实时读数。
- **依赖：** 无第三方运行时依赖。

```mermaid
graph LR
    A[Core Location] --> C[AltitudeSnapshot]
    B[Core Motion] --> C
    C --> D[ObservationService]
    D --> E[SwiftUI app]
    D --> F[App Group snapshot]
    F --> G[WidgetKit]
    E --> H[ActivityKit]
```

## 项目结构

```text
Altara.xcodeproj/         Xcode project and shared scheme
Altara/                 SwiftUI 应用、观测服务、地点与设置页面
AltaraWidgets/          桌面小组件、锁屏小组件与实时活动
Shared/                 观测模型、有效性判断与共享快照存储
Tests/                  Foundation-only 核心逻辑检查
docs/images/             README 页面图（经纬度已遮蔽）
```

</details>

## 验证与反馈

2026-12-01 已重新完成未签名 Release 设备构建与安装包下载校验。历史记录包含 24 项核心逻辑检查及 iPhone/iPad 模拟器检查；本次没有重跑完整逻辑回归。传感器精度、耗电、多日小组件刷新和不同系统版本仍需真机验证。

通过 [Issues](https://github.com/Nathanielguo/altara-altitude/issues) 反馈时，请附设备型号、系统版本、权限状态、读数时间与复现步骤；公开材料请遮蔽精确坐标。

## 许可

本项目采用 [MIT License](LICENSE)。

---

<p align="center"><sub>Created by Nathaniel Guo · 郭兆龙</sub></p>
