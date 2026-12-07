# BareNative/WebFront

⭐ 50 · C++ · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**面向 C++ 开发者的 header-only 响应式 UI 框架**

C++23 header-only UI 框架：应用逻辑保留在 C++，界面用 TypeScript/React 构建，成品嵌入单个可执行文件，可在原生窗口、系统浏览器或无头/嵌入式设备上离线运行。提供 `wf` 开发环境（构建、类型检查、Jasmine 测试、嵌入），应用可通过 MCP 成为自动化服务器，让编码代理检查运行中的应用、操作界面并调用选定的 C++ 函数。支持 WebSocket 二进制桥直接传输类型化数组，不依赖 Node.js/npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Header-only C++23，无独立运行时，UI 资产嵌入单可执行文件离线运行
- 应用可通过 MCP 成为服务器供编码代理构建、预览、测试与操作 UI
- 类型化数组经二进制 WebSocket 桥传输，无需 JSON/base64 转换
- 支持桌面（WebView2/WKWebView/WebKitGTK）、浏览器与 Jetson 等 ARM64 目标

## 适用场景

- 给现有 C++ 软件（含 CUDA 工作负载）添加响应式界面
- 让编码代理通过 MCP 代为开发、测试和嵌入 C++ 应用的 UI
- 为无头/嵌入式设备构建离线单文件图形界面

## 场景标签

 · 领域:开发者工具/C++ UI 框架

## 证据(README 行号)

> L14: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L98: - **An agent runs `wf` itself, through MCP.** Do not ask a person to type the commands. In a development build, the
> L49: **Keep CUDA in your C++ application, including on NVIDIA Jetson Orin Nano.** WebFront does not prescribe the comput

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-02 49 → 2026-12-07 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `5bcc530ea152` · [字段定义](../../DATASET.md)*
