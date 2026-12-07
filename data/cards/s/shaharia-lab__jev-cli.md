# shaharia-lab/jev-cli

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/shaharia-lab/jev-cli) · 组织维护

**对任意文本提问并返回校准概率的终端/CI/Agent 工具**

面向 TypeSafe AI 的 Jev 模型的非官方命令行客户端：发送文本与自定义问题，返回校准概率而非文本，答案以稳定退出码供 shell 与 CI 分支、以 JSON 供脚本、以 MCP 工具供 AI Agent。支持 yes/no、多选（最多 255 项）与量表三种题型，含批量运行（并发、退避、--resume）、离线校验与 dry-run 计价。仅计费输入 token，需 TypeSafe API key，Jev 只读字面意思，不能计数或算术。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种题型（noul/choice/score）返回校准概率，退出码为稳定契约
- MCP server 模式（jev mcp serve），带单次调用花费上限与默认拒绝的文件访问
- 批量运行支持并发、退避与 --resume，流式 JSONL/CSV
- 离线命令（validate/spec/schema/dry-run）无需 API key

## 适用场景

- 给工单分流：判断所属团队、紧急度与客户情绪
- CI 中判断提交是否面向用户变更以决定是否需要 changelog
- 批量给数据集打标签，中断后可续跑
- 把内容审核或意图判断接入 shell 脚本分支逻辑

## 场景标签

 · 领域:开发者工具/LLM推理客户端

## 证据(README 行号)

> L1: jev - ask typed questions about any text and get calibrated probabilities back, from your terminal, your CI job or y
> L6: Send it some content and a question you defined, get a calibrated probability, and branch on it
> L7: in a shell script, a CI job or an AI agent. It is a **semantic `if` statement** for your terminal.

## 星数曲线

```mermaid
xychart-beta
    title "shaharia-lab/jev-cli 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-22", "2026-12-03", "2026-12-07"]
    y-axis "stars" 37 --> 49
    line [38, 45, 46, 47, 48, 48]
```

2026-11-07 38 → 2026-12-07 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6c046af6843b` · [字段定义](../../DATASET.md)*
