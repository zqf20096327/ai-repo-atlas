# radicaltools/radical.tools

⭐ 137 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/radicaltools/radical.tools) · [官网](https://radical.tools) · 组织维护

**开源软件架构设计工作室：单一模型承载 C4、决策与治理**

以浏览器 Studio 与 CLI 组成的架构建模工具：C4 元素、领域实体、ADR、需求（EARS）、Gherkin 场景、状态机与适应度函数存于同一模型，八种视图（结构、流程、层级、矩阵、Wiki 等）均从该模型读取。提供 Radical Forge（由描述分阶段生成模型）、Radical Crucible（随机动作序列检验模型规则）、Concern Hub（九组治理问题包）与 radical check/federation/sense 等 CLI。模型存于浏览器本地或文件；编码代理经 MCP 读取与编辑模型。桌面安装包覆盖 macOS/Windows/Linux，浏览器版无需注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八种视图读取同一模型，图表以模型视图而非图片形式存在
- Radical Forge 将系统描述分阶段生成需求、领域模型与 C4 模型
- MCP 服务器支持编码代理读写模型，radical check 可入 CI
- AI 助手支持 OpenAI / Anthropic / Gemini / Ollama 生成与修改图

## 适用场景

- 为团队维护一份随代码演进的活架构模型
- 让编码代理在开发中读取并遵循架构模型
- 用 Concern 治理包补齐安全、合规等未决事项
- 从既有代码仓库提取模型要素生成 C4 视图

## 场景标签

 · 领域:软件开发/架构设计与治理

## 证据(README 行号)

> L3: **Open-source architecture studio: one living model of your system, for your team and your coding agents.**
> L25: Architecture diagrams go stale because they are pictures. In radical.tools they are **views of one model**. Every e
> L51: - **AI assistant**: chat with OpenAI / Anthropic / Gemini / Ollama to generate and modify diagrams

## 星数曲线

```mermaid
xychart-beta
    title "radicaltools/radical.tools 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-19 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `b8493ef5aaa5` · [字段定义](../../DATASET.md)*
