# LevapVeeskela/lv24-vigil

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/LevapVeeskela/lv24-vigil) · 个人维护

**用自有模型运行的本地优先代码安全审计 CLI 与 MCP 服务器**

以单个静态 Go 二进制分发：先用 263 条确定性规则扫描仓库（secrets、注入、加密、auth、IaC、CI、依赖、MCP 配置等），默认离线无需 API key 与 Docker；可选接入用户已有的模型端点做结果分级、高风险文件深审、生成修复 diff 与 STRIDE 风格威胁模型。提供 stdio MCP 服务器（14 工具/4 资源/5 prompts），输出 Markdown/JSON/SARIF/HTML，支持 CI 门禁与基线抑制。LLM 输出仅为建议性质。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 263 条确定性规则离线扫描，无需模型与网络
- MCP 服务器接入 OpenCode、Claude Code、Codex、Cursor 等 agent
- 修复 diff --apply 仅写工作区不提交，secrets 掩码
- 支持 CycloneDX/SPDX SBOM 生成与 osv.dev 依赖通告查询（可选）

## 适用场景

- 在本地离线扫描代码中的硬编码密钥与注入类漏洞
- 在 CI 流水线中用 --fail-on 与 SARIF 阻断含高危发现的 PR
- 把扫描、解释、修复、复检交给已有 agent 会话完成
- 为企业配置模型白名单以自控安全审计数据流向

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: > **Your code. Your model. Your findings.** Vigil runs 263 deterministic
> L40: > needs no model; LLM output is advisory and Vigil is not a replacement for a
> L91: |🔍|**263 deterministic rules**|Secrets, injection, crypto, auth, web, config/IaC, CI, dependencies, MCP configurati

## 星数曲线

```mermaid
xychart-beta
    title "LevapVeeskela/lv24-vigil 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b097972758ac` · [字段定义](../../DATASET.md)*
