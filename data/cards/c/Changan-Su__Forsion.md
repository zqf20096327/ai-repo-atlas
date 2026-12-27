# Changan-Su/Forsion

⭐ 241 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Changan-Su/Forsion) · [官网](https://forsion.net) · 个人维护 · 中文 README

**本地优先的个人知识库工作台，内置可操作本地文件的 AI agent**

Forsion 是一个本地优先的第二大脑工作台：笔记、文件与项目以本地 Markdown 等纯文件形式保存，内置 agent Tangu 在回答前读取本地文件，输出可保留为组件/笔记，文件改动可逐项撤销。提供块编辑器、数据库、白板、PDF 标注、插件系统（官方插件 20+）与插件商店；支持四档审批级别、多 agent 协作、主动 agent Muse 与 AGENT.md/HUMAN.md 人机协作文件。桌面端功能最全（可操作本地文件与命令），另有 Web、Android、终端与无界面 HTTP/SSE 服务。云服务 Forsion Island 为 Beta 且不包含在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tangu agent 读取本地文件后回答，文件改动逐条列出并可撤销
- 模型可切换：托管模型、自有 API key、OpenAI 兼容端点、本地 Ollama、订阅登录
- 插件系统：日历本身即插件，支持 Tangu 在沙盒中代写插件
- 跨端同步默认不上云，逐项选择同步；另有终端 CLI 与 HTTP/SSE 服务

## 适用场景

- 在本地 Markdown 知识库中与 AI 对话处理笔记和文档
- 通过插件扩展工作台界面与 agent 工具
- 让 agent 自动执行计划任务并经审批后修改文件
- 多设备（桌面/Web/Android/终端）共享同一账号与 agent

## 场景标签

`知识库管理` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Forsion is a local-first second-brain workbench.** Your notes, files and projects sit on one desk on your own com
> L61: - **Any model.** Forsion-hosted models, your own API keys, OpenAI-compatible endpoints, local Ollama, or a supporte
> L92: |**Desktop** macOS · Windows · Linux|The most complete. Only here can Tangu work with local files, run commands and

## 星数曲线

```mermaid
xychart-beta
    title "Changan-Su/Forsion 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 216 --> 244
    line [218, 220, 221, 223, 226, 228, 229, 231, 233, 234, 235, 239, 238, 239, 240, 241, 242, 241, 241]
```

2026-11-28 218 → 2026-12-27 241（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0bc2bd149a23` · [字段定义](../../DATASET.md)*
