# LittleChenLiya/dsh-superagent

⭐ 69 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/LittleChenLiya/dsh-superagent) · 个人维护 · 中文 README

**面向 DSH 的插件：把一句目标拆成并行任务线并汇总交付**

DeepSeek Harness 的调度插件：用户给出一句目标后，它读取仓库结构（模块、入口、依赖、约定）后拆解任务，派给多个会话并行执行（默认最多四条），进度与产物回流到同一条对话，跑完输出汇总；写工作区外文件等提权动作需用户确认，长任务支持续跑与定时触发。以 DSH 插件形式安装（@xiangyixie/dsh-superagent@0.27.8），默认路由 deepseek-official / deepseek-flash，需设置 DEEPSEEK_API_KEY；子任务仅支持一层委派，共用 DSH 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句目标拆成可并行的任务线，默认最多四条同时推进
- 本地仓库 ontology 扫描生成模块/入口/依赖知识卡，不调用付费模型、不修改源码
- 提权动作以卡片形式停下确认，产物按工作目录校验，未找到即报错
- 任务笔记与用户画像跨项目存取，宿主重启后长任务可续跑

## 适用场景

- 同时推进论文实验、作业、游戏开发等多路任务时统一调度
- 让插件读取仓库结构后自动分派并跟踪开发子任务
- 长任务后台跑完自动生成汇总与交付物

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: dsh-superagent 接手这层调度。说一句目标，它拆成能并行的任务线，派给会话去跑。每条线的进度、产物和你中途补的要求，都回到同一条对话。跑完给一份汇总，只有需要你拍板时才停下来问。
> L22: 1. **装。** 桌面端侧边栏 **插件** → **Add plugin** → `@xiangyixie/dsh-superagent@0.27.8`；或命令行：

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/dsh-superagent 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 63 --> 70
    line [64, 69]
```

2026-12-03 64 → 2026-12-04 69（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `cf8424480091` · [字段定义](../../DATASET.md)*
