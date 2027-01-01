# Sweet-Papa-Technologies/StepForge

⭐ 7 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Sweet-Papa-Technologies/StepForge) · [官网](https://step.fofo.dev) · 组织维护

**本地神经网络为任意歌曲生成 StepMania/ITGmania 舞谱**

桌面应用（Tauri 构建），提供 macOS/Windows/Linux 安装包，将歌曲转为 Beginner 至 Challenge 五档难度的舞谱并一键装入 ITGmania。核心是内置于应用、CPU 上经 ONNX Runtime 运行的 StepForge Flow 模型（RhythmNet 9.6M + ChoreoNet 15.2M 参数），流程含节拍检测、步点放置、足部可行性搜索及 v1.9 版的 Polisher 后处理。无账号、无 API key、不上传音频；v1.9 舞谱未在该基准上评分，Beginner 为最弱难度，产品自述处于 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 24.8M 参数双网络模型，CPU 上经 ONNX Runtime 本地运行
- 五档难度一次生成，含 BPM 变化与 stop 处理，足部模型保证物理可跳
- 可调密度/跳步/冻结/交叉等滑杆，支持片段级重写与内置试听
- 基准测试与人类谱对比报告及模型卡随仓库提供

## 适用场景

- 给自己或乐队的歌快速生成可玩的跳舞机谱面
- 在 ITGmania 中试玩、修改并安装生成的歌曲包
- 社区谱师用滑杆定制密度与技巧风格后微调谱面

## 场景标签

 · 领域:音乐游戏/内容生成工具

## 证据(README 行号)

> L11: **Turn any song into playable StepMania / ITGmania dance charts, on your own computer.**
> L14: a few seconds, then installs them straight into ITGmania. The charting is done by
> L149: 2. **Place.** *RhythmNet* (9.6M parameters) reads the music on a musical grid of

## 星数曲线

```mermaid
xychart-beta
    title "Sweet-Papa-Technologies/StepForge 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-25 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `574e918e7c6f` · [字段定义](../../DATASET.md)*
