# guaardvark/guaardvark

⭐ 411 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**本地自托管 AI 工作室：文件问答、桌面代理、代码集群与多模态生成**

在自有 GPU 上运行的集成 AI 工作室，功能覆盖本地 RAG（pgvector 混合检索、重排序、页级引用）、使用真实桌面与浏览器的屏幕代理、并行编码代理集群、LoRA 训练，以及本地视频、图像、音乐与语音生成；内置 MCP 服务器（50+ 工具）与 17 个 agent 技能，可被 Claude Code、Cursor 等编码代理驱动。通过 install.sh 脚本或 Docker 安装，无遥测，出口路径集中在 egress.json 声明，桌面/shell/浏览器工具需用户允许后开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器与 17 个 agent 技能，可接入 Claude Code/Cursor/Codex/Gemini CLI 等代理
- 本地 RAG：关键词+向量混合检索、cross-encoder 重排序、PDF 页级引用、隔夜 autoresearch 调参
- 本地生成：15 个视频模型、多款图像模型、音乐/配音/受同意门控的语音克隆、LoRA 训练
- 三级消息路由（Reflex/Instinct/Deliberation）按延迟选择处理路径

## 适用场景

- 在自己的机器上与本地文档问答并保留页级出处
- 让编码代理通过 MCP 调用 GPU 生成图像、视频或音乐
- 在本地训练角色 LoRA 并跨图像/视频保持人物一致
- 并行运行多个编码代理分别处理重构任务

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L74: - **Chat with your own files.** Local RAG on pgvector: keyword and vector search fused per query, cross-encoder rer
> L79: - **Video generation.** 15 local video models across six families (Wan 2.2, LTX, HunyuanVideo, CogVideoX, PAN 2, an

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 311 --> 420
    line [320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411]
```

2026-11-15 320 → 2026-12-14 411（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a11416f5105b` · [字段定义](../../DATASET.md)*
