# yzfly/TokenCode

⭐ 40 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/yzfly/TokenCode) · 个人维护

**终端 Coding Agent 的 Rust 复刻：一个循环加一个 bash 工具**

Microsoft FreeHand 的 Rust 实现：会话循环把对话发给模型、执行其 bash 工具调用并回填结果，构建为约 5 MB 的单个静态二进制。提供交互终端会话、`-p` 无头运行（stdout 输出最终回复或 JSON 事件流）与浏览器 Web 界面三种形态；端口包括 OpenAI/Anthropic/OpenAI-compatible 三类 HTTP 接入、MCP 客户端、hooks、skills、会话压缩与成本统计。会话文件与 FreeHand 共存于 `~/.freehand`，二者可互相续接会话；`PORTING.tsv` 记录各模块移植状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制（约 5 MB），沙箱无需 Python 即可运行
- 与 FreeHand 会话目录/配置/登录凭证互通，可互相续接会话
- 三种 CLI 形态：交互终端、`-p` 无头执行、`web` 浏览器界面
- 提供差分测试脚本与 FreeHand 逐请求比对验证

## 适用场景

- 在终端以无头模式批量执行编码任务并解析 JSON 事件流
- 在已有 FreeHand 会话/配置的环境中直接换用 Rust 二进制
- 同时开多个会话并通过 Web 界面管理文件与 Git 工作台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A terminal coding agent in Rust: one loop that sends the conversation to the model, runs the `bash` tool calls it
> L22: `--model`, `--effort`, `--provider {openai-responses,anthropic,openai-chat}`, `--api-base` and `--api-key-env` work
> L54: - The three providers over HTTP and server-sent events: OpenAI Responses, Anthropic Messages (spoken directly, the

## 星数曲线

```mermaid
xychart-beta
    title "yzfly/TokenCode 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-30", "2027-01-02"]
    y-axis "stars" 34 --> 41
    line [35, 37, 39, 40, 40]
```

2026-12-04 35 → 2027-01-02 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2b5d56bb9786` · [字段定义](../../DATASET.md)*
