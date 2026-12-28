# shanjeevrajendran/cloakroom

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shanjeevrajendran/cloakroom) · [官网](https://cloakroom.sh/) · 个人维护

**在 AI 编码 agent 读取前掩蔽本机密钥与 PII 的本地工具**

以 hook 形式挂在 Claude Code、Codex、Gemini CLI、Cursor 等 agent 的工具调用前后：进入方向用规则加本地检测模型找出密钥与个人信息，替换为会话内一致的占位符；写出与命令执行前再把真实值还原。映射对存储在本机加密 vault，密钥放 OS keystore。除一次性模型下载外数据不出本机；无法校验的内容会被扣留而非放行。提供 doctor、exposure、give、proxy 等命令，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 双向掩蔽：读入时替换占位符、写出前还原真实值
- 加密 vault 存映射，密钥放 OS keystore，agent 无法读取
- 本地检测模型（PII-Tracer）+ 规则双通道，可切 CLOAKROOM_MODE=rules 纯规则模式
- exposure 命令列出 agent 见过的密钥以便轮换

## 适用场景

- 使用 AI 编码 agent 时防止 .env 里的密钥进入模型上下文
- 发现并轮换曾被 agent 读到过的泄露密钥
- 通过本地掩蔽代理保护不支持 hook 的工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: **Cloakroom masks API keys, passwords and personal data on your machine before your AI coding agent sees them, and
> L61: Cloakroom runs as hooks: checks the agent calls before and after each tool call. On the way in, pattern rules plus 
> L87: ||Claude Code|Codex (CLI, app)|Gemini CLI|Cursor (editor, agent)|

## 星数曲线

```mermaid
xychart-beta
    title "shanjeevrajendran/cloakroom 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-28"]
    y-axis "stars" 13 --> 22
    line [14, 15, 17, 18, 19, 20, 21]
```

2026-11-29 14 → 2026-12-28 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0370b73013b3` · [字段定义](../../DATASET.md)*
