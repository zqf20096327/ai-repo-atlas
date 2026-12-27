# xiweicheng/ai-helper

⭐ 19 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/xiweicheng/ai-helper) · [官网](https://xiweicheng.github.io/ai-helper/) · 个人维护 · 中文 README

**让大模型亲手操作网页的开源浏览器插件**

以浏览器扩展形式提供的 AI 助手：通过 ReAct 推理循环驱动 48 个内置工具，可点击、填表、拖拽、上传文件并执行终端命令，支持 MCP 协议扩展与多智能体协作。附带本地知识库（RAG）、本地 ONNX 语音识别、定时任务、目标模式（独立完成度校验）、工具预选与 token 预算管理等机制；本地文件与终端操作需安装可选的本地 Agent 服务，带三级命令安全策略与回收站。上架 Chrome Web Store 与 Microsoft Edge，采用 MIT 许可。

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

- ReAct 循环 + 48 个内置工具，实际操作网页元素（含 Shadow DOM）
- MCP 协议扩展与多智能体/子任务分发
- 本地知识库（RAG）与本地语音识别，数据不出本机
- 目标模式：temperature-0 独立 JSON 校验完成度

## 适用场景

- 一句话自动填写复杂表单并批量上传附件
- 总结 Bilibili/YouTube/PDF 页面并导出 Word
- 让 AI 读取本地文档、执行命令并管理 Git
- 定时巡检页面并把结果写入会话

## 场景标签

`浏览器自动化` `AI 助手` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### The open-source browser extension that lets LLMs actually operate web pages
> L21: **AI Helper product introduction** (~4 min · narrated): complete walkthrough of the ReAct reasoning loop, 48 built-

## 星数曲线

```mermaid
xychart-beta
    title "xiweicheng/ai-helper 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-27"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 19, 19]
```

2026-11-28 15 → 2026-12-27 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b3ed1f2d7d95` · [字段定义](../../DATASET.md)*
