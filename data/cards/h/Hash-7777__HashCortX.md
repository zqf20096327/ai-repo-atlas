# Hash-7777/HashCortX

⭐ 222 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先桌面 AI 工作台：聊天、编码代理、Agent 团队与 ERP**

基于 Tauri v2 的 Mac/Windows 桌面应用，提供七个工作区：多模型聊天、编码代理 HashGentic、Agent 团队画布、3D 模型生成、ERP 构建、财务解析与代码沙箱。核心机制是权限门控的代理框架：命令与文件修改需用户批准并写入审计日志，编码代理通过运行测试验证改动，diff 可撤销。文档检索（RAG）内置 bge-small-en-v1.5 本地嵌入模型，可离线运行。限制：密钥明文存储，构建未签名，云模型需自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 22 家云服务商配合本地密钥，支持 Ollama 与本地模型应用
- HashGentic 编码代理：运行测试验证、diff 保留/撤销、沙箱命令执行
- 本地 RAG：PDF 按段落索引，内置 bge-small-en-v1.5 离线嵌入模型
- Agent 团队画布与 MCP 业务系统连接

## 适用场景

- 在单一桌面应用中切换使用多家云模型与本地模型
- 让编码代理在真实项目上改代码并自证测试通过
- 对 PDF/笔记做完全本地化的问答检索
- 用对话描述业务生成带收银、库存的 ERP 应用

## 场景标签

`多智能体` `编码 Agent` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L7: Chat, a coding agent, agent teams, a 3D CAD forge and an ERP builder,
> L78:  HashGentic A coding agent on your real project: file tree, diffs, terminal, Undo
> L130: Attach a PDF or a text file in chat with the knowledge base switched on (in Agents), and HashCortx can answer from

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 183 --> 225
    line [186, 188, 190, 197, 200, 201, 200, 201, 202, 207, 208, 214, 220, 222]
```

2026-11-27 186 → 2026-12-26 222（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `59c4c5cb31a1` · [字段定义](../../DATASET.md)*
