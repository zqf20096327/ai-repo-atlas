# xq5564/duko-agent

⭐ 3 · Java · MIT · 推送 2026-12-04 · [GitHub](https://github.com/xq5564/duko-agent) · 个人维护 · 中文 README

**Android 端侧 AI 个人智能体客户端：沙箱执行与手机 GUI 操控**

运行在 Android 端侧的 AI 个人执行官与自主智能体客户端，采用 Gradle 单仓双渠道架构（direct 极客版 / store 商店版）。核心机制包括：免 Root 的 ARM64 Ubuntu 24.04 PRoot 沙箱（极客版专属）执行 Shell/Python/CLI 工具链；通过无障碍服务、无线 ADB 自配对与 VirtualDisplay 虚拟屏三级通道后台操控目标 App，配合 SoM 视觉框选实现点击输入；FSRS 间隔重复错题本支持拍照裁剪与 AI 题目解析；发送大模型前做隐私脱敏，敏感操作强制人工确认。预编译 APK 发布于 GitHub Releases，需 JDK 17 与 Android SDK 自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 Root ARM64 Ubuntu 24.04 PRoot 沙箱，本地执行 Shell/Python/CLI 工具链（极客版）
- VirtualDisplay 虚拟屏后台操控目标 App，配合 SoM 视觉框选点击与输入
- 无障碍服务 + 无线 ADB 自配对 + Root 增强的三级执行通道
- FSRS 间隔重复错题本，支持拍照裁剪、AI 题目解析与变式生成

## 适用场景

- 让 AI 智能体在手机上代为操控 App 完成操作
- 在手机本地沙箱中运行命令行与 Python 工具
- 拍照收录错题并用 FSRS 算法安排复习
- 需要发送前脱敏与支付/删除操作人工确认的场景

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8: **督客 Duko（人设：「督可」）** 是一款运行在 Android 端侧的 **AI 个人执行官与自主智能体客户端**。
> L31: 2. **手机 GUI 智能体与虚拟屏并发操控 (`com.duko.app.phone`)**
> L35:  - 支持拍照框选裁剪（`ImageCropHelper`）、AI 题目解析与变式生成、手写演算草稿纸（`SketchPadView`）、离线 KaTeX 数学公式渲染及 **FSRS 间隔重复记忆调度算法（`FsrsEngine

## 星数曲线

```mermaid
xychart-beta
    title "xq5564/duko-agent 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-05 4 → 2026-12-18 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf8d71cc2ead` · [字段定义](../../DATASET.md)*
