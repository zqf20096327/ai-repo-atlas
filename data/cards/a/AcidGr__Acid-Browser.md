# AcidGr/Acid-Browser

⭐ 51 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AcidGr/Acid-Browser) · 个人维护 · 中文 README

**内置 AI Agent 的 Android WebView 浏览器**

基于 Android 原生 WebView 构建的浏览器，无 AndroidX 或第三方大型 SDK 依赖，提供多标签页、书签历史、无痕模式、ABP 广告拦截、用户脚本引擎与多线程下载管理。AI 部分包含悬浮对话窗、多模型接入（OpenAI 兼容接口）、DOM 语义蒸馏驱动的网页自动化工具（observe/click/fill 等 16 个 action）、本地沙盒文件读写与 bash 执行，以及遵循 Model Context Protocol 的本地 MCP 网关。提供人工接管机制与前台锁定。安装为构建输出的 APK，源码构建需 JDK 8+ 与 Android SDK。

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

- 基于页内 DOM 语义蒸馏的 Agent 网页交互，主路径不依赖视觉模型
- 本地 MCP 网关（JSON-RPC 2.0，Bearer Token 鉴权）并附 stdio 桥接脚本
- ABP 广告拦截与 ==UserScript== 用户脚本原生支持
- 5 个注册工具：browser/read/write/edit/bash 共用沙盒工作区

## 适用场景

- 在 Android 手机上让 AI Agent 代为完成网页点击、填表等操作
- 需要广告拦截与用户脚本的日常安卓浏览
- 通过本地 MCP 网关把浏览器能力接入外部模型客户端
- 下载管理场景下的网盘直链与断点续传

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Acid Browser** 是一款基于 Android 系统原生 `WebView` 构建的浏览器，无 AndroidX 或第三方大型 SDK 依赖，内置自主 AI Agent 对话循环、本地沙盒工作区、用户脚本引擎、ABP 
> L55: - **多模型接入**：内置主流模型厂商目录并支持自定义 OpenAI 兼容接口（含本地无鉴权服务如 Ollama / vLLM），支持接口 `/models` 列表拉取与连通性测试。

## 星数曲线

```mermaid
xychart-beta
    title "AcidGr/Acid-Browser 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 55
    line [6, 10, 11, 12, 13, 14, 17, 19, 27, 35, 39, 40, 43, 46, 47, 49, 48, 51]
```

2026-11-08 6 → 2026-12-07 51（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bedf0a535500` · [字段定义](../../DATASET.md)*
