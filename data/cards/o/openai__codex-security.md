# openai/codex-security

⭐ 14,862 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**给开发者的代码安全漏洞扫描 CLI 与 TypeScript SDK**

OpenAI 开源的应用安全工具：通过 CLI（cs 命令）、TypeScript SDK、Codex 插件或 GitHub Action 对代码仓库执行漏洞扫描，输出 Markdown 格式的发现报告与扫描范围清单，支持指定路径扫描、验证发现、从其他扫描器导入结果，并可让 Codex 修补或验证修复。运行需 Node.js 22.x/24.x/26.x 与 Python 3.10+，扫描需登录，报告可能含源码与凭据需先审阅再分享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI、TypeScript SDK、Codex 插件与 GitHub Action 四种使用方式
- 扫描结果输出为带 REPORT 标记的 Markdown 报告
- 支持从其他扫描器导入发现结果
- GitHub Action 示例按扫描设置约 $5 费用上限且默认不使任务失败

## 适用场景

- 在终端对仓库运行安全扫描并查看发现报告
- 在 CI 中按周定时扫描仓库并按严重度阈值设置 PR 检查
- 在 Codex 中让 AI 对认证与授权类发现进行修补和验证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Codex Security is an open-source application security harness for finding,
> L6: `@openai/codex-security` TypeScript SDK.
> L103: Scans support OpenAI, Amazon Bedrock, OpenRouter, and Fireworks AI.

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14255 --> 14917
    line [14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597, 14615, 14647, 14671, 14690, 14703, 14714, 14741, 14755, 14785, 14788, 14797, 14814, 14835, 14849, 14862]
```

2026-11-25 14,310 → 2026-12-24 14,862（+552）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60336ea6f4d2` · [字段定义](../../DATASET.md)*
