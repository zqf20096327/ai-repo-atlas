# experdot/pointer

⭐ 91 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/experdot/pointer) · [官网](https://github.com/experdot/pointer/wiki) · 个人维护 · 中文 README

**面向个人用户的本地 Markdown 存储式桌面 AI 聊天应用**

基于 Electron 的桌面 AI 聊天应用，主打隐私与纯文本对话：用户自行配置 OpenAI 兼容端点（base URL、API key、模型名），支持按消息切换模型、流式输出带推理内容。对话以树形分支组织，历史以 Markdown 文件存储于本地普通目录，配 SQLite 索引；支持导入 ChatGPT/DeepSeek 聊天数据、多账号多工作区。明确不支持 MCP、内置搜索与音视频。三平台提供安装包，macOS 包为未签名测试构建，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话历史以 Markdown 文件本地存储，可被外部编辑并同步回 UI
- 树形分支消息历史与长对话大纲、话题、全文搜索
- 导入 ChatGPT / DeepSeek 聊天数据，多格式导出矩阵
- 无遥测、无行为追踪，请求直达用户配置的服务

## 适用场景

- 把 AI 对话记录当作 Markdown 文件纳入自己的备份与 git 管理
- 在同一会话中混合使用多个模型并沿分支探索不同回答
- 从 ChatGPT/DeepSeek 迁移历史对话到本地管理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L15: Pointer is a desktop AI chat app built around security and privacy. Choose your models, explore different ideas thr
> L30: - Configure multiple LLMs (base URL, API key, model name) and reusable model parameter configs (system prompt, temp

## 星数曲线

```mermaid
xychart-beta
    title "experdot/pointer 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-29"]
    y-axis "stars" 89 --> 93
    line [92, 91, 90, 92, 90, 91, 91]
```

2026-10-27 92 → 2026-11-29 91（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ddb15ffd424a` · [字段定义](../../DATASET.md)*
