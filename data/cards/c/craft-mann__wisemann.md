# craft-mann/wisemann

⭐ 6 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/craft-mann/wisemann) · [官网](https://www.craftmann.app/wisemann/) · 组织维护 · 中文 README

**本地离线的引用式文档问答 Mac 应用，保护隐私**

面向处理机密文档的后台人员（财务、HR、法务、运营），WiseMann 读取用户指定文件夹并回答问题，每条回答附编号引用并高亮出处片段，找不到则回答 not found。内置 llama.cpp（Metal）引擎，下载 Qwen3/bge-m3 模型后离线运行，无遥测无账号；也可接 LM Studio 或 Ollama 作为引擎。提供 CLI 与 MCP 服务器（默认关闭、按应用审批、分级权限），当前仅支持 Apple Silicon + macOS 14+，应用约 300 MB，不含 OCR、云端连接器与自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条回答附引用出处，无依据则回答 not found（逐句校验）
- 模型下载后完全离线运行，无遥测、无账号，数据留存本机
- 内置 llama.cpp（Metal）引擎，亦可接 LM Studio / Ollama
- 同一动作层提供应用按钮、CLI 与 MCP 三种入口，带权限分级

## 适用场景

- 对无法上传云端的合同、发票、内部文档做本地问答
- 用引用出处核验每条回答对应的原文段落
- 让 AI agent 通过 MCP/CLI 以受控权限查询文档库

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L41: WiseMann reads the folders you choose and answers questions in plain words. **Every claim links to the exact passag
> L59: 6. **AI-native.** Everything the app does, the command line and AI agents can do too, through one action layer. Age
> L84: |**Models**|Built-in engine (llama.cpp on Metal), plus LM Studio and Ollama; download, load, unload, remove; verifi

## 星数曲线

```mermaid
xychart-beta
    title "craft-mann/wisemann 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-23"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-03 4 → 2026-12-23 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `68402c2512b0` · [字段定义](../../DATASET.md)*
