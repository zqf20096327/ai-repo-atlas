# gantrly/mobius-guard

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/gantrly/mobius-guard) · [官网](https://huggingface.co/gantrly) · 组织维护

**LLM 应用的开源防火墙：拦截注入、流式脱敏密钥与 PII**

以代理（proxy）形式部署在 LLM 应用与模型 API 之间：用户消息与工具结果经分类器检测提示注入与有害请求，支持流式传输中替换密钥/PII 且不中断响应。自带 Fortress-XS（81 MB，默认）与 Fortress-Base（308 MB，可选）两个 Apache-2.0 分类器，基于 DeBERTa 并以 INT8 ONNX 在 CPU 上运行，无 torch 依赖。提供红队评测工具（基于 garak 的 26 种变异探测）与密封保留集评测。兼容 OpenAI/Anthropic SDK，改一个 base URL 即接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式中途脱敏：分块拆开的密钥/PII 也能替换，流不断
- 自带两个分类器（DeBERTa INT8 ONNX，CPU 运行，无 torch）
- 基于 garak 的红队工具（26 种变异形式，百万级尝试）
- 代理兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages

## 适用场景

- 给已上线的 LLM 应用加提示注入防火墙
- 在流式输出中实时抹除密钥和个人数据
- 对自己的防护配置做红队评测并核对保留集结果

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  An open-source firewall for LLM apps.
> L40: |**Drop-in proxy**|OpenAI Chat Completions, OpenAI Responses and Anthropic Messages, streamed or not. Change one ba

## 星数曲线

```mermaid
xychart-beta
    title "gantrly/mobius-guard 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `38a44deb5728` · [字段定义](../../DATASET.md)*
