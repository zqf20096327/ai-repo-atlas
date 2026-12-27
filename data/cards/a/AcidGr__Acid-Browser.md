# AcidGr/Acid-Browser

⭐ 66 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AcidGr/Acid-Browser) · 个人维护 · 中文 README

**内置 AI Agent 的轻量 Android WebView 浏览器**

基于 Android 原生 WebView 构建的轻量浏览器，无 AndroidX 与第三方大型 SDK 依赖。除常规浏览功能（多标签页、书签、历史、无痕模式、ABP 子集广告拦截、用户脚本、多线程下载、WebDAV 备份同步）外，内置自主 AI Agent 对话循环：通过页内 DOM 语义树句柄与原生触摸操控网页，支持截图视觉观测、人工接管机制，并提供遵循 Model Context Protocol 的本地 MCP 网关供外部客户端调用浏览器与工作区工具。需自备模型 API Key 或本地 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 通过 [e1..eN] 语义句柄与原生 MotionEvent 操控网页，含人工接管机制
- 本地 MCP 服务网关（127.0.0.1:3090，JSON-RPC 2.0 + Bearer Token），暴露 browser/read/write/edit/bash 工具
- 支持自定义 OpenAI 兼容端点与本地无鉴权服务接入
- 轻量 ABP 子集广告拦截与用户脚本（Userscripts）支持

## 适用场景

- 在手机上用自然语言让 Agent 代为完成网页搜索、填表、下载等操作
- 通过本地 MCP 网关让桌面端 AI 客户端调用浏览器自动化工具
- 需要广告拦截与用户脚本的轻量 Android 浏览方案

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Acid Browser** 是一款基于 Android 系统原生 `WebView` 构建的轻量浏览器，无 AndroidX 或第三方大型 SDK 依赖，内置自主 AI Agent 对话循环、应用私有工作区（`acid_wor
> L49: ### AI 对话窗、技能与本地 MCP
> L51: - **多模型接入**：内置主流模型厂商目录并支持自定义 OpenAI 兼容端点（含 Ollama / vLLM 等本地无鉴权服务），支持 `/models` 列表拉取与连通性测试。

## 星数曲线

```mermaid
xychart-beta
    title "AcidGr/Acid-Browser 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 32 --> 69
    line [35, 39, 40, 43, 46, 47, 49, 48, 51, 53, 54, 55, 56, 59, 60, 62, 63, 65, 66, 66]
```

2026-11-28 35 → 2026-12-27 66（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ab066abc5777` · [字段定义](../../DATASET.md)*
