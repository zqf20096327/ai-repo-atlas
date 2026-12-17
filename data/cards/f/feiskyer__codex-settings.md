# feiskyer/codex-settings

⭐ 247 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/feiskyer/codex-settings) · 个人维护 · 中文 README

**为 Codex CLI 用户提供开箱即用的配置、Profiles 与 Skills 合集**

面向 Codex CLI 的配置与技能仓库：提供整套可克隆为 ~/.codex 的 config.toml、多个模型提供商 Profiles（copilot-gateway/ChatGPT/Azure/OpenRouter/LiteLLM）以及 12 个 Skills（深度调研、图像生成、YouTube 字幕提取、Issue 修复、PR 审查、会话交接等）。支持以 Codex Plugin Marketplace 方式按需安装 Skills，或整体克隆；默认权限为 approval_policy=never 与 danger-full-access，README 提示在信任环境使用。MIT 许可，含中文 FAQ 与安全提醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 Skills：深度调研、图像生成、GitHub Issue/PR 处理、会话交接等
- 5 套模型提供商 Profiles 与 LiteLLM 兼容层配置
- 支持 Codex Plugin Marketplace 安装或整仓克隆为 Codex Home
- 附 copilot-gateway 与 LiteLLM 两种本地网关认证路径

## 适用场景

- 为 Codex CLI 配置多模型切换与本地网关认证
- 给 Codex 添加深度调研、图像生成等技能
- 按需复制单个 Profile 或 Skill 到已有 Codex 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 给 Codex CLI 加上深度调研、图片生成、浏览器调试等能力，配好多模型切换，开箱即用。
> L17: - **灵活切换模型**：预置 copilot-gateway、ChatGPT、Azure OpenAI、OpenRouter 和 LiteLLM/GitHub Copilot Profiles。
> L267: ## Skills（技能）

## 星数曲线

```mermaid
xychart-beta
    title "feiskyer/codex-settings 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-15", "2026-12-17"]
    y-axis "stars" 244 --> 251
    line [250, 249, 248, 246, 245, 246, 247, 247]
```

2026-11-18 250 → 2026-12-17 247（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `929a4a22d51a` · [字段定义](../../DATASET.md)*
