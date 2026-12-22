# aunysillyme/agent-personalizer

⭐ 23 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/aunysillyme/agent-personalizer) · [官网](https://agent-personalizer.aunysillyme.dev) · 个人维护

**为多个 AI 编码工具统一生成并同步 custom instructions**

以 npm CLI 形式运行的本地工具：从单一来源（用户档案 USER.md、确认/拒绝条目 LEARNED.md、规则源）渲染出各 AI 工具各自读取的指令文件（CLAUDE.md、AGENTS.md、GEMINI.md、ChatGPT 粘贴文件等），并提供漂移检查、会话开始注入、隐私字符串门禁等三级机制。安装时询问目标 AI 与是否读取历史会话（默认拒绝）；渲染器与安装器不做网络调用、不发送遥测。需要 Node 22+。非 Anthropic/OpenAI/Google/Anysphere/Nous Research 官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份档案与规则源渲染为各 AI 各自的指令文件
- 漂移检查：生成副本偏离源时检查失败
- 经确认的条目（LEARNED.md）跨所选 AI 目标共享
- 安装器/渲染器无网络调用、无遥测

## 适用场景

- 在 Claude Code、Codex、Cursor、Gemini CLI、ChatGPT 之间共享同一份个人偏好与规则
- 长期使用中防止各工具的 custom instructions 漂移
- 把每轮对话纠正沉淀为可复用的规则条目

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI custom instructions kept in sync across every AI you use:** Claude Code, Codex, Cursor, Gemini CLI, Gemini (via
> L9: **What you get:** One profile and one rule source, rendered into the exact file each AI reads, with a check that fai
> L92: The tool runs locally after `npx` fetches the package. The installer and renderer make no network calls and send no

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/agent-personalizer 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-22"]
    y-axis "stars" 13 --> 24
    line [14, 16, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-23 14 → 2026-12-22 23（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8bb1a5c1997a` · [字段定义](../../DATASET.md)*
