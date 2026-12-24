# mihaellenic/opencode-modeltier

⭐ 4 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mihaellenic/opencode-modeltier) · [官网](https://www.npmjs.com/package/opencode-modeltier) · 个人维护

**OpenCode V2 插件：按层组管理模型池并统一路由**

为 OpenCode V2 提供模型层组（tier）机制的插件：在全局或项目级 jsonc 配置中定义模型池，之后在任何需要填写模型名的位置（agent 文件、opencode.jsonc、CLI、模型选择器）使用 modeltier/<tier> 选择。会话开始时从层组随机选定一个模型并在整个会话保持，子 agent 各自独立选取。提供 /modeltier 审阅与变更（diff 确认后应用）、/modeltier-stats 用量统计及侧边栏路由计数。条目支持 provider/model 格式与 #reasoning effort 后缀，自定义层组数量与命名不限。MIT 许可，通过 opencode plugin add 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次定义模型池，处处以 modeltier/<tier> 引用
- 全局 ~/.config/opencode/modeltier.jsonc 与项目级 .opencode/modeltier.jsonc 两级配置，项目层组覆盖同名全局层组
- 会话开始随机选定模型并在会话内保持，子 agent 独立选取
- /modeltier 命令以 diff 预览方式修改层组分配，/modeltier-stats 统计模型使用频次

## 适用场景

- 新模型上线时只改一处配置即可让所有 agent 使用
- 按 cheap/standard 等层组为不同子 agent 分配模型
- 查看当前会话与子 agent 的模型路由统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Model tiers for OpenCode V2.
> L31: - Entries are `provider/model`, from providers you have configured.

## 星数曲线

```mermaid
xychart-beta
    title "mihaellenic/opencode-modeltier 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f7bfcec2d831` · [字段定义](../../DATASET.md)*
