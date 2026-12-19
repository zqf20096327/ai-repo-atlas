# Dogwind221/img2img-studio

⭐ 10 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Dogwind221/img2img-studio) · 个人维护 · 中文 README

**面向 Agent 环境的图生图技能：识图路由+多供应商出图**

以 Agent Skill 形式提供的图生图工作台，面向 DeepSeek Harness / Claude Code / Codex 等环境。流程为识图（多模态模型 read_image 或纯文本模型走 vision 链）→ 结构化描述 → 按风格/场景路由 → 经降级链调用生成通道出图。提供电商套图（白底主图、详情页 PDP、平台尺寸等）与照片艺术两类风格。依赖 Node.js 18+，核心脚本零第三方依赖；可选安装 DSH 插件获得设置面板与图片编辑器。ChatGPT 网页通道无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商自动降级链：chatgpt-web / codex-cli / DashScope / OpenAI 兼容 / Z.AI / 豆包 / MiniMax / 本地服务
- 识图门路由：多模态模型直读，纯文本模型走 vision.js 链
- 电商套图与照片艺术（editorial/revival/fusion/zine 三风格）预设
- 批量并发出图、质量预设（1k/2k）、i2i 参考图与额度错误立即切换

## 适用场景

- 电商商品图批量生成平台套图
- 无 API key 用 ChatGPT 网页账号出图
- 为 Agent 会话添加图生图能力

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 把一张图（或几张图）变成你想要的各种新图：**识图 → 按风格/场景 → 按生成通道 → 出图**。
> L5: 面向 DeepSeek Harness / Claude Code / Codex 等 Agent 环境的可移植 Agent Skill。
> L29: - **多供应商自动降级**：DashScope 通义千问（默认，性能+最新模型优先）、OpenAI 兼容 API、Z.AI GLM-Image、Seedream 豆包、MiniMax、本地 chatgpt-web 类服务、Cod

## 星数曲线

```mermaid
xychart-beta
    title "Dogwind221/img2img-studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `560277dcdd01` · [字段定义](../../DATASET.md)*
