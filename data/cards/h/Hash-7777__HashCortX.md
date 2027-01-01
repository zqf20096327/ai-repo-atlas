# Hash-7777/HashCortX

⭐ 227 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先桌面 AI 工作台：聊天、编码代理与 ERP 一体**

基于 Tauri v2 的 Mac/Windows 桌面应用，含七个工作区：多提供商聊天（22 家云服务加本地模型）、HashGentic 编码代理（带沙箱与权限确认的 harness）、多代理协作画布、3D 模型生成、ERP 生成器、财务数据读取与不可信代码检查。文档 RAG 用内置 bge-small-en-v1.5 离线索引。无后端、无遥测、无需账号，MIT 许可。Mac 需 macOS 13.3+，构建需 Node 18+ 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 家云提供商自带密钥，支持 Ollama 与通用本地模型接口
- HashGentic 编码代理：diff 保留/撤销、测试验证、命令沙箱（macOS/Linux/Windows）
- 本地 RAG：PDF/文本在本机分块索引，嵌入模型 bge-small-en-v1.5 内置离线运行
- ERP 工作区可生成含收银、库存与报表的商店应用

## 适用场景

- 在一个桌面应用中同时使用云模型与本地模型聊天
- 在自己的项目仓库里运行带权限确认与沙箱的编码代理
- 在本地离线检索 PDF 与笔记并基于其回答问题
- 为小店生成收银与库存管理应用

## 场景标签

`多智能体` `编码 Agent` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### Every AI model. One desktop. Nothing leaves without you.
> L58:  Every model, side by side Twenty-two cloud providers with your own keys, Ollama, and any local model app that spea
> L86:  HashGentic A coding agent on your real project: file tree, diffs, terminal, Undo

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 194 --> 230
    line [197, 200, 201, 200, 201, 202, 207, 208, 214, 220, 222, 224, 225, 226, 227, 227]
```

2026-12-03 197 → 2027-01-01 227（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dc98e108fe66` · [字段定义](../../DATASET.md)*
