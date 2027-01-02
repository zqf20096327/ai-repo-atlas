# devxdh/tokrim

⭐ 140 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://devxdh.github.io/cli-token-savers/) · 个人维护

**为 AI 编码 agent 压缩终端输出的本地 Rust CLI 工具集**

单个离线 Rust 二进制（tkr），围绕 AI 编码 agent 提供六类工具：通过 shell hook 自动修剪 cargo test/git/gh 等命令输出（保留错误、行号、JSON）、约 11ms 的 AI diff 审查（标记泄露密钥、新依赖、被跳过的测试）、跨 10 个 agent 的会话交接（生成脱敏简报）、带预算的代码打包与密钥擦除、本地日志的 token 消耗分析，以及含 4 个只读工具的本地 MCP 服务器。100% 本地运行，无账号、无遥测。README 附带基准测试并声明 shell 密集型工作节省约 11-20%，文件编辑型工作基本持平。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- shell hook 自动修剪终端输出并保留 .raw 备份路径
- tkr review 约 11ms 审查 AI diff，标记密钥/依赖/测试问题
- 跨 Antigravity、Claude Code、Codex 等 10 个 agent 的会话列表与交接
- tkr mcp 本地服务器提供 run_compact/recall_raw/code_outline/stats 四个只读工具

## 适用场景

- AI agent 读取命令输出时自动去除冗余日志、节省 token
- 提交前检查 AI 生成代码中的泄露密钥与新增依赖
- 达到速率限制时把上下文交接给另一个编码 agent 继续
- 向 Claude/ChatGPT/Gemini 网页版粘贴代码时打包并擦除密钥

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Local DevTools for AI coding.
> L5:  One tiny, offline Rust binary to save tokens on noisy output , review AI diffs , switch agents without losing conte
> L23:  Works for devs, solo builders, and vibe coders. 100% local: no account, no cloud proxy, no extra AI calls, no tele

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 154
    line [7, 14, 18, 24, 37, 51, 57, 73, 91, 106, 109, 118, 137, 139, 141, 141]
```

2026-12-16 7 → 2027-01-02 141（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `630e21389d6c` · [字段定义](../../DATASET.md)*
