<div align="center">

![沙洛克 Banner](PublishRes/KV.png)

# 沙洛克 · FP Sanlock

**TapTap 聚光灯 21 天 GameJam 作品（编辑特别推荐奖）· 2D “神奇相机” 创意解谜平台跳跃游戏**

[![TapTap](https://img.shields.io/badge/TapTap-%E6%B2%99%E6%B4%9B%E5%85%8B-00D9C5?style=flat-square)](https://www.taptap.cn/app/779111?os=pc)
[![Award](https://img.shields.io/badge/TapTap%20GameJam-%E7%BC%96%E8%BE%91%E7%89%B9%E5%88%AB%E6%8E%A8%E8%8D%90%E5%A5%96-F59E0B?style=flat-square)](https://www.taptap.cn/app/779111?os=pc)
[![Unity](https://img.shields.io/badge/Unity-2022.3.53f1c1-222C37?style=flat-square&logo=unity)](https://unity.com/)
[![URP 2D](https://img.shields.io/badge/URP%202D-14.0.11-4C566A?style=flat-square)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[TapTap 游戏主页](https://www.taptap.cn/app/779111?os=pc) · [前作《FP Gravity》](https://github.com/fpgames/fp-gravity)

</div>

---

## 游戏简介

**《沙洛克》（FP Sanlock）** 是我们在 **TapTap 聚光灯 21 天 GameJam**（主题：**「你确定这不是 BUG 吗？」**）中创作的 2D 平台跳跃解谜游戏，荣获该届赛事**编辑特别推荐奖**（TapTap 评分 **9.6**）。

> *Flash Party 沙洛克来到充满 bug 的房间里，寻找他的狗狗……你能不能发现真正的 bug，把零食带给狗狗？*

玩家将扮演《派对之星 / Flash Party》中的沙袋仔侦探 **沙洛克（Sanlock）**，手持一台能把游戏世界当“画布”编辑的**神奇相机**——框选并拍下房间里的 Tilemap 地形与互动机关，再把截图直接“粘贴”到场景的任意位置，甚至旋转 90°、放大取景框，用各种意想不到的“合法卡 Bug”手法搭桥、造墙、借力弹射，把零食顺利带给狗狗！

> 本仓库已从原始双 GameJam 合集仓库的 `fake-bug` 分支拆分为独立开源工程，同时保留了完整的提交历史（并对历史中遗留的注释版 TapSDK 凭证完成了全面脱敏）。我们的上一届 48 小时 GameJam 作品 **《FP Gravity》** 见 [fpgames/fp-gravity](https://github.com/fpgames/fp-gravity)。

---

## 实机演示视频

<div align="center">

[![沙洛克 实机演示预览（点击观看完整 1080p60 有声视频）](PublishRes/GameplayPreview.webp)](https://www.taptap.cn/video/5314269)

**完整 1080p60 有声视频（1分33秒）**：[TapTap 在线观看](https://www.taptap.cn/video/5314269) · [GitHub Release 下载 MP4 原片](https://github.com/fpgames/fp-sanlock/releases/download/v1.1.0/fp-sanlock-gameplay.mp4)

</div>

---

## 实机画面

| 充满 Bug 的房间探索 | 神奇相机框选与复制地形 |
| :---: | :---: |
| ![实机画面 1](PublishRes/GameplayScreenshot1.png) | ![实机画面 2](PublishRes/GameplayScreenshot2.png) |

| 截图覆盖与机关联动 | 任意角度弹射与重力电梯解谜 |
| :---: | :---: |
| ![实机画面 3](PublishRes/GameplayScreenshot3.png) | ![实机画面 4](PublishRes/GameplayScreenshot4.png) |

<p align="center">
  <img src="PublishRes/GameplayScreenshot5.png" alt="实机画面 5" width="75%" />
</p>

---

## 核心玩法与特色

- **神奇相机：截图复制与覆盖粘贴 (`SnapShotManager` / `SnapUseManager`)**：
  - 实时捕获指定网格范围内的 Tilemap 地形与可拷贝场景物件（`ElementSnapBound` / `SnapCloneColliderHelper`）。
  - 将拍下的内容以半透明预览拖拽到任意位置确认粘贴，直接覆盖并重建真实碰撞体与机关实例，随时可回收恢复原地形。
- **相机能力成长 (`SnapSizeUpgrade` / `SnapRotateUpgrade`)**：
  - 探索关卡解锁 **5×5 取景框扩容**（`reward5x5`）与 **顺时针 90° 旋转粘贴**（`rewardRotate`），把横向墙壁变成竖向踏板、把地面弹簧转成侧面推进器。
- **“把 Bug 玩成机制”的创意机关**：
  - **任意方向弹射弹簧板 (`LaunchPlatform`)**：配合相机旋转实现多角度弹射与侧向跃升。
  - **重力电梯系统 (`GravityElevator` / `GravityElevatorController`)**：踩上下降、离开上升，配合复位开关与阻挡检测形成联动谜题。
  - **区域钥匙、机关门与狗狗终点 (`AreaKey` / `AreaReceiver` / `Door` / `KeyItem` / `DogInteraction`)**：收集道具、打开门禁，最终把零食带给狗狗触发通关演出。
- **自动网格与描边可视化 (`TilemapOuterOutline` / `TilemapGridLinesDrawer`)**：帮助玩家直观判断可截取的格子边界与碰撞轮廓。

---

## 操作方式

项目使用 Unity New Input System，支持键鼠与手柄操作：

| 动作 | 键鼠 | 手柄 | 说明 |
| :--- | :--- | :--- | :--- |
| 移动 | `W` `A` `S` `D` / 方向键 | 左摇杆 | 沙洛克移动 |
| 跳跃 | `Space` | 南键 (`A` / `×`) | 跳跃 |
| 进入拍照 / 截图 | `Q` | `LT` (左扳机) | 打开相机取景框，截取地形与机关 |
| 使用 / 粘贴截图 | `E` | `RT` (右扳机) | 调出已拍截图并放置到场景中 |
| 移动取景框 / 预览 | 鼠标左键拖动 | 右摇杆 | 调整截图或粘贴位置 |
| 取消拍照 / 粘贴 | `Esc` | 东键 (`B` / `○`) | 退出当前相机模式 |
| 攻击 / 交互 | `J` | 西键 (`X` / `□`) | 破坏木箱等互动 |
| 重置 | `R` | `Start` | 回到最近存档点（`CheckPoint`） |

---

## 快速开始

### 环境要求

- **Unity 版本**：`2022.3.53f1c1`（或兼容的 Unity 2022.3 LTS 版本）
- **主要依赖包**：URP 2D `14.0.11`、Unity Input System `1.11.2`、Cinemachine `2.10.4`、DOTween

### 克隆与运行

> **Windows 用户提示**：`CustomPackages/` 中包含路径较深的 IDE 集成文件，克隆时请开启 `core.longpaths` 避免路径过长报错。

```bash
git clone -c core.longpaths=true git@github.com:fpgames/fp-sanlock.git
```

1. 打开 **Unity Hub**，点击 **Add project from disk** 选择克隆下来的 `fp-sanlock` 目录。
2. 在 Unity Editor 中打开启动场景 `Assets/Scenes/GameStart.unity`（或直接打开主关卡场景 `Assets/Scenes/GameMain.unity`）。
3. 点击 **Play** 即可直接试玩，无需额外外部 SDK 配置。

---

## 项目结构

```text
fp-sanlock/
├── Assets/
│   ├── Plugins/Demigiant/DOTween/       # DOTween 补间动画插件
│   ├── Resources/
│   │   ├── Audio/                       # BGM 与音效
│   │   ├── Character/                   # 角色与互动资源
│   │   ├── Level/                       # WorldGrid、SnapMachine、弹簧板、电梯、升级道具等 Prefab
│   │   ├── Shader/                      # 截图遮罩与特效 Shader
│   │   ├── Sprites/                     # 沙袋仔侦探动画帧、场景与机关贴图
│   │   ├── Tileset/                     # 房间 Tilemap 图块集
│   │   ├── UI/                          # UI 贴图与字体
│   │   └── SnapManager.prefab           # 神奇相机核心预制体
│   ├── Scenes/
│   │   ├── GameStart.unity              # 标题与启动场景
│   │   └── GameMain.unity               # 主关卡场景
│   ├── Scripts/
│   │   ├── FrameWork/                   # SnapShotManager、SnapUseManager、Tilemap 描边、事件总线等
│   │   ├── GamePlay/
│   │   │   ├── Environment/             # GravityElevator、LaunchPlatform、DogInteraction、Upgrade、Door 等
│   │   │   ├── Platform/                # 移动平台系统
│   │   │   ├── Player.cs                # 沙洛克角色控制与状态机
│   │   │   └── PlayerCopyFly.cs         # 截图交互飞行/联动表现
│   │   ├── Input/                       # New Input System 动作表与输入管理
│   │   └── UI/                          # 提示文本等 UI 组件
│   └── Shaders/                         # 自定义着色器
├── CustomPackages/                      # 编辑器本地扩展包
├── Packages/                            # UPM 依赖清单
├── ProjectSettings/                     # Unity 工程配置
└── PublishRes/                          # TapTap 发布用 KV、实机截图、Logo 与 Aseprite 源文件
```

---

## Shout-out & 致谢

从 48 小时的《FP Gravity》到 21 天拿下编辑特别推荐奖的《沙洛克》，这两届聚光灯 GameJam 最开心的事就是和默契满分的搭档一起折腾创意、把“假 Bug”做成真乐趣！**Huge shout-out to：**

- **[@srfhuman](https://github.com/srfhuman) (srf)** — 核心搭档！两届 GameJam 一路同行，深度参与《沙洛克》神奇相机机制、关卡试验田与手感调优，把一个个疯狂的点子打磨成高分作品。
- **[@Xzhhhh414](https://github.com/Xzhhhh414) (Xzhhhh414)** — 核心搭档！两届 GameJam 并肩爆肝，从角色控制、机关系统到美术与关卡落地全程给力，是团队最稳的支柱。
- **[@MagicLizi](https://github.com/MagicLizi)** — 共同开发与开源整理。

也感谢在 **TapTap 聚光灯 21 天 GameJam** 中试玩、给出 **9.6** 高分评价和提出宝贵建议的所有玩家与评审老师！

---

## License

本项目采用 [MIT License](LICENSE) 开源协议。

> 注：仓库中涉及的第三方插件（如 DOTween）及《派对之星 / Flash Party》相关二创角色素材遵循各自原有版权与许可条款，请勿直接用于商业发行。
