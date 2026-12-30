# condense-chat/dense

⭐ 16 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/condense-chat/dense) · [官网](https://condense.chat) · 组织维护

**给 Claude Code/Codex 等 coding agent 压缩上下文、省 token 的 CLI 代理**

开源 CLI，启动用户已有的 coding agent（Claude Code、Codex、OpenCode、Kimchi），并把模型请求经 Condense 托管压缩代理路由，合并重复发送的文件读取、diff 与测试日志，按会话展示 token 节省与费用估算。安装器自动检测已装 agent 并可同时接管 Claude Desktop 与 Codex 桌面应用；提供 dense info/usage/doctor 等命令查看节省与诊断；依赖浏览器登录 Condense 账号，默认会话内容七天不活跃后删除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过托管压缩代理路由 Claude Code/Codex/OpenCode/Kimchi 的模型请求
- 基准重放：11,712 轮会话输入 token 减少 72.7%，估算成本 $861.28→$312.20
- dense persist 可让常用启动命令默认走压缩路由，并可卸载恢复
- /dense:info 与 dense info 查看会话及累计 token 节省与费用估算

## 适用场景

- 长时间调试会话中减少重复上下文发送、降低模型开销
- 在 Claude 订阅额度内完成更多工作量并查看估算节省
- 复现离线基准重放报告，比较压缩前后的 token 计费

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Use fewer tokens in Claude Code, Codex, OpenCode, and Kimchi.** A long debugging session can send the same file re
> L43: `dense kimchi` routes any OpenAI- or Anthropic-compatible provider Kimchi has, for that one process. That includes 
> L45: - **Not routed:** native Gemini and Vertex, AWS Bedrock, the ChatGPT subscription rows, and local or `http` endpoin

## 星数曲线

```mermaid
xychart-beta
    title "condense-chat/dense 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a84b0e7398bf` · [字段定义](../../DATASET.md)*
