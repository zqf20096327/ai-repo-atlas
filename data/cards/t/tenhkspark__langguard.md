# tenhkspark/langguard

⭐ 22 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tenhkspark/langguard) · 个人维护

**让日语用户保持 LLM 输出为日文表记的检查与钩子工具**

以单文件 Python 脚本（Python 3.9+，仅标准库）提供的日文表记守护工具：入口在 OpenAI 兼容网关（LiteLLM 回调）的 system 中注入一行输出语言指令；出口用 CLI 扫描生成文本中的简体字/中文词混入并给出合格/注意/不合格判定，支持 CI、pre-commit、git hook 等部署方式，并提供 Hermes Agent 出口插件自动改写不合格行。仅检查字形与词汇，不判断语义；繁体字、英语/韩语混入不检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 入口（LiteLLM 网关回调注入 system 行）+ 出口（CLI 扫描判定）两段机制
- 提供 tune/calibrate 命令按环境实测输出补充词表与阈值
- 内置 Qwen4 专用 profile 包（fail_hits=1）与 Hermes 出口插件
- 含 AGENTS.md，供 Claude Code、Codex、Cursor 等 AI 代理直接集成

## 适用场景

- 为日语文档仓库配置 CI 检查，拦截中文混入的提交
- 通过 LiteLLM 网关为全部客户端自动注入日语输出指令
- 对中文输出较多的本地模型环境用 calibrate 调整词表

## 场景标签

 · 领域:LLM 基础设施/输出质量校验

## 证据(README 行号)

> L7: 1. **入口**: リクエストの先頭 system に「出力言語は日本語。他の言語の語や字形が混ざった箇所は日本語に直す」という1行を足す（OpenAI 互換のゲートウェイ用フック）。どのクライアントから来ても効き、往復は増えない
> L82: ## OpenAI 互換のゲートウェイ（LiteLLM）の入口フックとして使う
> L134: 1. **CI**（全員に効く。いちばん確実）: `python3 langguard.py snippet ci` をコピーして `.github/workflows/langguard.yml` に置く。リポジトリ全体を検査

## 星数曲线

```mermaid
xychart-beta
    title "tenhkspark/langguard 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-19"]
    y-axis "stars" 15 --> 23
    line [16, 20, 21, 22, 22]
```

2026-12-06 16 → 2026-12-19 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `34f5a30cfcc9` · [字段定义](../../DATASET.md)*
