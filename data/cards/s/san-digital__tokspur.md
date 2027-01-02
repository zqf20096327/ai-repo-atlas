# san-digital/tokspur

⭐ 30 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/san-digital/tokspur) · [官网](https://tokspur.com) · 组织维护

**在 Apple silicon Mac 本地运行 Qwen 并接入编程代理的服务器**

tokspur 是一个本地 LLM 推理服务器：在 macOS（26+、M1–M5、统一内存 32 GB 起）上下载并运行 Qwen4-35B-A3B（32 GB）或 Flash-Next（128 GB），配合 DFlash2 投机解码 drafter 启动本地 API。服务器提供 OpenAI Chat Completions/Responses 与 Anthropic Messages 协议、stdio MCP 工具，支持 KV 缓存复用、多 agent 并发、live forking 分支回复与 SSD 断点恢复。附带合同审阅流程：按政策比对条款并在 Word 中打开建议修改。通过签名公证的安装脚本分发，模型下载后可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地服务器提供 OpenAI Chat Completions/Responses 与 Anthropic Messages 协议及 stdio MCP
- DFlash2 投机解码与共享前缀缓存，Qwen4 在 32 GB 起、Flash-Next 在 128 GB 起可运行
- live KV forking 可从同一对话点派生最多 3 条分支回复
- 合同审阅工作流：标注并保留脚注与连字符，建议修改可在 Word 中打开

## 适用场景

- 在 Mac 上离线运行 Qwen，为 OpenCode/Codex CLI/编辑器提供本地模型
- 让编程代理连接本地大模型进行代码工作
- 按自有政策审阅 Word 合同并接受/拒绝建议措辞
- 在长摘要生成过程中追加独立提问并查看两条回复

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: tokspur serve --drafter dflash2 --shared-prefix-cache
> L167: The server supports OpenAI Chat Completions and Responses, plus Anthropic Messages. For MCP tools, configure your 

## 星数曲线

```mermaid
xychart-beta
    title "san-digital/tokspur 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `25a50f58e74b` · [字段定义](../../DATASET.md)*
