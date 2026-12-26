# TerraByte-Dev/hinge-auto

⭐ 106 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/TerraByte-Dev/hinge-auto) · 组织维护

**用视觉 LLM 在安卓模拟器上按用户标准自动筛选约会资料**

在 Android 模拟器上运行真实 Hinge 应用，通过 ADB 驱动滑动：对每个资料滚动截取约 7 帧并拼接成图，交给 Claude 或本地 Ollama 模型按用户自编 rubric 判定，输出跳过或点赞加个性化开场白，再模拟点击执行。默认 Anthropic 后端，可切 Ollama 免费运行。附带自建 rubric 模式文件、坐标校准脚本、自资料扫描报告功能。README 明确声明该自动化违反 Hinge 服务条款，存在封号风险，定位为教学实验工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拼接帧视觉 + 强制结构化决策的 LLM 判定循环
- Claude 与 Ollama 双后端可切换，Ollama 本地免费运行
- 用户自定义 rubric 模式文件（含年龄区间、语气模板、预置开场白）
- scan_self.py 对用户本人资料生成改进建议 Markdown 报告

## 适用场景

- 按自己写的择偶标准自动批量筛选资料
- 在 DRY_RUN 模式下调试 rubric 不消耗每日点赞额度
- 扫描自己的主页并获取照片与提示语的改进建议

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: HingeAuto is what you get when you point a vision-LLM at a phone screen and let
> L26: the verdict — skip, or like with a personalized opener. It runs on **Claude** out
> L52: Drives an Android emulator running Hinge through ADB. For each profile it

## 星数曲线

```mermaid
xychart-beta
    title "TerraByte-Dev/hinge-auto 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 106]
```

2026-12-18 104 → 2026-12-26 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f419cdcd6c1a` · [字段定义](../../DATASET.md)*
