# sovit79/galaxy-ai-call

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sovit79/galaxy-ai-call) · [官网](https://sovit79.github.io/galaxy-ai-call/) · 个人维护 · 中文 README

**让三星手机通话变成 LLM 对话的 Termux 自动化工具**

在 Samsung Galaxy 手机上通过 Termux 运行的 Python 工具：用户输入提示词与号码，经 Shizuku（rish）以 shell 权限拨号，手机切换到三星 Text Call（Bixby Text Call）模式，对方语音转为屏幕文字，LLM 逐轮生成回复并由三星 TTS 朗读。无 root、无 VoIP，使用本机 SIM 与号码。提供 Web PWA 与 CLI 两种入口，含语气控制、开场白规则、提示词润色、来电接听与摘要。依赖支持 Text Call 的机型（One UI 5.1+）与 OpenAI 兼容 API 端点，每轮延迟约 2–4 秒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拨号后自动切换到 Samsung Text Call，LLM 逐轮应答
- Shizuku/rish 无 root 拨号与 UI 自动化，使用本机 SIM
- 语气控制（반말/존댓말/auto）与提示词润色为通话简报
- Web PWA 与 CLI 双入口，支持来电接听与 3 行摘要

## 适用场景

- 用一句提示词让 AI 代打电话问询或传话
- 开启来电监视后让 AI 接听并生成通话摘要
- 韩语/英语环境下以指定语气进行文字通话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Type an instruction, give a number, and your Galaxy dials it. When the call connects, the phone
> L60: |Model|any OpenAI-compatible endpoint. Default: Alibaba Model Studio **Token Plan**|

## 星数曲线

```mermaid
xychart-beta
    title "sovit79/galaxy-ai-call 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4e250666f539` · [字段定义](../../DATASET.md)*
