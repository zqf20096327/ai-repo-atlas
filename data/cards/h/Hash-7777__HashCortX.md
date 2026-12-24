# Hash-7777/HashCortX

⭐ 220 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先的多模型 AI 桌面工作台：聊天、编码 Agent、ERP 与 3D**

基于 Tauri v2 的桌面应用（macOS/Windows），包含七个工作区：多提供商聊天、编码 Agent HashGentic（读项目、按权限模式编辑、用测试验证、可回退）、Agent 团队画布、3D Forge、ERP 生成器、财务文件读取与恶意代码检查沙箱。本地知识库用内嵌 bge-small-en-v1.5 做检索；提供安装包下载与源码构建路径，源码构建需 Node 18+ 与 Rust。MIT 许可，无后端与遥测，密钥明文存储且未签名。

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

- 22 家云提供商加 Ollama/本地模型，密钥自持
- HashGentic 编码 Agent：diff 编辑、测试验证、命令沙箱
- 本地 RAG：PDF/文本在本机索引检索，离线可用
- 3D Forge 输出 STL/OBJ/3MF/STEP，ERP 可生成含收银台的店铺应用

## 适用场景

- 用一个桌面应用同时使用多家云模型与本地模型
- 在真实项目中运行带权限控制与测试验证的编码 Agent
- 离线环境下对本机文档做问答检索
- 描述业务生成带收银与库存的店铺应用

## 场景标签

`多智能体` `编码 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L35:  Every model, side by side Twenty-two cloud providers with your own keys, Ollama, and any local model app that spea
> L55:  HashGentic A coding agent on your real project: file tree, diffs, terminal, Undo
> L107: Attach a PDF or a text file in chat with the knowledge base switched on (in Agents), and HashCortx can answer from

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 170 --> 218
    line [174, 179, 186, 188, 190, 197, 200, 201, 200, 201, 202, 207, 208, 214]
```

2026-11-25 174 → 2026-12-24 214（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9ce17e9e7933` · [字段定义](../../DATASET.md)*
