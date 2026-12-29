# kimbo128/trustmebro

⭐ 8 · HTML · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kimbo128/trustmebro) · [官网](https://kimbo128.github.io/trustmebro/) · 个人维护

**为 AI 回答生成可离线验证的签名回执的 Agent 技能**

TrustMeBro 是一个开放 Agent Skill：对 AI 回答做 SHA-256 哈希并用 ECDSA P-256 签名，把时间、用户、主机、模型写入 AISIG v1 纯文本回执，随文本一起传播；任何人可用浏览器验证页、技能命令或 OpenSSL 离线核验，输出 VALID/ALTERED/INVALID/MALFORMED 四种结果。回执不证明内容真实或确由 AI 生成。支持 Claude Code 插件、gh CLI、npx 等多种 agent 安装方式，回执可嵌入 C2PA manifest，另附 ALCOA+/GxP 映射。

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

- AISIG v1 纯文本签名回执格式（SPEC.md，CC BY 4.0）
- 三种独立验证途径：浏览器静态页、技能脚本、纯 OpenSSL
- Windows 下私钥锁定在 TPM，不可导出
- 支持 reviewer 会签（countersignature）与源文档哈希记录

## 适用场景

- 让本地运行的 agent 为回答附上可转发的签名回执
- 收到带 aisig 块的文本时离线核验是否被改动
- 在 GxP/ALCOA+ 流程中为 AI 输出留审计凭证

## 场景标签

 · 领域:AI 内容溯源/安全

## 证据(README 行号)

> L77: TrustMeBro is an open Agent Skill, so it works with any agent that supports skills:
> L145: TrustMeBro is the friendly face. Underneath is **AISIG**, a deliberately boring open format (SPEC.md):
> L149: - **Boring cryptography.** SHA-256, ECDSA P-256 (ES256) or RSA. Built into every OS, every browser and OpenSSL.

## 星数曲线

```mermaid
xychart-beta
    title "kimbo128/trustmebro 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-16 6 → 2026-12-29 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e7fe8e371feb` · [字段定义](../../DATASET.md)*
