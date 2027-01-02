# yiios/llm-api-purity-check

⭐ 6 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/yiios/llm-api-purity-check) · [官网](https://www.aiapipk.com/detect/) · 组织维护 · 中文 README

**本地审计第三方 LLM API 中转的纯净度检测 CLI**

零依赖 Node.js CLI，用于在本地审计第三方 LLM API 中转/网关：通过单字符探针检测条件性提示注入、38 模型 1–355 数值指纹识别模型替换/降级、两轮请求验证 Prompt Caching 真实命中率、对比 /v1/responses 回显的指令与工具检测篡改、可选验证 Anthropic thinking 签名与多模态图像透传。支持 OpenAI Chat/Responses 与 Anthropic Messages 协议，密钥仅本地使用不上传；另提供 Agent Skill 可装入 Claude Code/Cursor 等客户端，以及配套在线验证站点。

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

- 1–355 数值指纹法检测模型替换与降级（内置 38 模型 7 家族离线库）
- A/B/C 单字符探针分级判定条件性提示注入
- 两轮前缀请求验证 Prompt Caching 真实命中率与 TTFT 下降
- 35+ 白名单头分类 16 种上游通道（仅信息展示，不惩罚 unknown）

## 适用场景

- 使用第三方 API 中转前检测是否存在模型替换或降级
- 排查 Coding Agent 账单异常中的缓存失效与 token 虚增
- 审计中转是否注入系统指令或额外工具定义
- 在不上传 API key 的前提下完成本地审计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: A **zero-dependency** CLI tool to audit third-party LLM API proxies, gateways, and relays **100% locally (zero API 
> L40: Supports **OpenAI Chat (`/v1/chat/completions`, with modern `max_completion_tokens` & automatic HTTP 400 parameter 
> L124: |Capability|`llm-api-purity-check` (CLI)|AIAPIPK Online (`/detect/`)|

## 星数曲线

```mermaid
xychart-beta
    title "yiios/llm-api-purity-check 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3893d876b42c` · [字段定义](../../DATASET.md)*
