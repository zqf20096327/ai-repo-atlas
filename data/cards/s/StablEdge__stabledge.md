# StablEdge/stabledge

⭐ 23 · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/StablEdge/stabledge) · 组织维护 · 中文 README

**桌面 AI agent：本机直连模型 API 完成编码与办公任务**

基于 Tauri/Rust 宿主 + Python agent 引擎的桌面应用：连接用户自选的云或本地模型 API，密钥存于系统凭据库，数据不经厂商服务器。能力覆盖仓库级代码修改（自带编辑器/终端、Git worktree、CI 日志修复）、文件与浏览器操作、Word/Excel/PowerPoint 直接编辑、并行子代理（独立分支合并前审查）、本地知识库索引、长期记忆与用量成本统计。危险操作需人工审批，更改可整体或部分撤销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行子代理在各自 git 分支工作，审查后合并
- 本地知识库索引文档且不上传；API 密钥仅存系统凭据库
- 直接编辑 Word/Excel/PowerPoint 并带版本快照与撤销
- 支持 MCP、插件、技能与 15 种 UI 语言

## 适用场景

- 让 agent 修复构建失败并跑通测试
- 一句话把发票 PDF 汇总成 Excel
- 在家通过 IM 遥控自己电脑上的任务
- 多语言团队按项目规则文件约束代码风格

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: StablEdge Me: an AI agent that actually gets work done on your computer
> L25: Connect OpenAI, Anthropic, DeepSeek, Qwen, Kimi and other providers, any OpenAI- or Anthropic-compatible API, or lo


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bc9a40cbc997` · [字段定义](../../DATASET.md)*
