# myccarl/ai-shortVideo-pipeline

⭐ 855 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**自托管 AI 短视频工作台：一个想法生成成片**

自托管的 AI 短视频生产流水线：从主题、参考视频或产品照片出发，规划分镜并在画布上关联主角、场景与道具，逐镜头生成、审阅与重拍。提供 24 个效果模板（镜头运动、转场、产品镜头）、产品带货视频（口播、字幕、logo、价目卡）、逐条审阅与部分重拍、每条成本估算与月度限额、多客户工作区隔离，以及订单到交付的商用流程（默认关闭）。架构为 Python API + Java Gateway + 前端，Docker Compose 一键启动；另有打包 Python 与 FFmpeg 的 Windows/macOS 桌面测试版；支持 Feishu 或纯浏览器工作台，可用本地假流水线零成本运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个效果模板与 9:16/1:1/16:9 时长比选项
- 画布关联主角/场景/道具，仅标记受影响镜头重拍
- 视频模型可配置并按序回退，每次生成前给出成本估算
- 多客户工作区、预算/月度限额与客户端移动端审阅

## 适用场景

- 把产品照片和卖点生成带口播字幕的带货短视频
- 用统一角色形象分镜制作故事短片并逐镜头审阅修改
- 工作室按客户隔离工作区、跟踪订单与收支交付成片

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Animate a photo or turn a single idea into a finished film.
> L116: |🏢 **Multi-customer** Username/password sign-in, one workspace per customer, isolated data and separate limits.|🔌 
> L158: - Docker Desktop ≥ 24

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 840 --> 919
    line [889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849, 852, 853, 854, 854]
```

2026-12-04 889 → 2027-01-02 854（-35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b4c35e03da35` · [字段定义](../../DATASET.md)*
