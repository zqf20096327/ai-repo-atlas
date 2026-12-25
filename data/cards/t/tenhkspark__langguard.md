# tenhkspark/langguard

⭐ 22 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tenhkspark/langguard) · 个人维护

**保持日语 LLM 输出纯净的入口注入与出口检查工具**

面向用日语写作/产出文档与回复的用户，解决多语言模型在日语输出中混入简体字或中文词汇的问题。机制分两段：入口通过 OpenAI 兼容网关（LiteLLM 回调）在 system 顶部注入一行输出语言指令；出口用纯 Python CLI 扫描生成文本，依据约 2,400 字的简体专用字表与中文词汇表给出合格/注意/不合格判定，可接 CI、pre-commit 与 Hermes Agent 插件（后者支持自动改写混入行）。仅依赖 Python 3.9 标准库，不依赖模型或 GPU；只检查字形与词汇，不评判语义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 入口/出口两段机制：网关注入一行 system 指令 + CLI 字表扫描判定
- 仅用 Python 3.9 标准库实现，无第三方依赖，CPU 数毫秒级检查
- tune/calibrate 可按环境实测输出调整词表，附 Qwen4 专用 profile
- 提供 CI、pre-commit、客户端包装、Hermes 插件等多种出口部署方式

## 适用场景

- 在 CI 或 pre-commit 中拦截混入中文的日语文档提交
- 通过 LiteLLM 网关统一保证所有客户端的日语回复
- 为日语输出混入较多中文的模型环境做词表校准
- 让 AI Agent 按 AGENTS.md 自动集成日语输出检查

## 场景标签

 · 领域:LLM 基础设施/输出质量保障

## 证据(README 行号)

> L74: |**a) 入口**|`litellm_hook.py`（実体は `langguard.py`）|ゲートウェイの `config.yaml` → `litellm_settings.callbacks` に1行|ゲートウェイを通る
> L200: langguard は**モデルにもGPUにも依存しません**。検査は文字列を見るPythonだけで、入口はOpenAI互換のAPIに1行足すだけです。以下のうち「推測」と書いた行は実測していません。
> L10: 想定読者は**日本語で書く人**です。日本語の文書・UI・応答を、日本語の表記（常用漢字・ひらがな・カタカナ）に保つ道具です。判定するのは表記だけで、文の意味や質は見ません。

## 星数曲线

```mermaid
xychart-beta
    title "tenhkspark/langguard 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-25"]
    y-axis "stars" 15 --> 23
    line [16, 20, 21, 22, 22]
```

2026-12-06 16 → 2026-12-25 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c893166553e9` · [字段定义](../../DATASET.md)*
