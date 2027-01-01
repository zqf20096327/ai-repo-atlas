# BareNative/WebFront

⭐ 59 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**为 C++23 程序提供 TypeScript/React 界面的 header-only GUI 库**

一个 header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 编写，经二进制 WebSocket 桥通信，最终嵌入单一可执行文件，可在原生窗口（WebView2/WKWebView/WebKitGTK）或浏览器中运行，也可部署到 headless 与嵌入式设备。不依赖 Node.js/npm，锁定依赖版本。开发环境提供 wf 工具链（创建、预览、类型检查、Jasmine 测试），并通过 MCP 让编码 agent 驱动同一工作流。支持 Vulkan/Metal 场景在窗口中的原生渲染。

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

- header-only C++23 库，无需 Node.js/npm，UI 资产嵌入单一可执行文件
- 通过 MCP 支持编码 agent 创建、预览、类型检查、测试并嵌入界面
- 二进制 WebSocket 桥直接传输数值数组与标准容器，无 JSON/base64 转换
- 支持 Windows/macOS/Linux/iOS/Android/Jetson 等平台的系统 WebView

## 适用场景

- 给现有 C++/CUDA 项目加一个现代响应式界面
- 让编码 agent 通过 MCP 按自然语言描述生成并预览 UI
- 为嵌入式或 headless 设备交付浏览器可访问的界面

## 场景标签

 · 领域:开发者工具/GUI 框架

## 证据(README 行号)

> L49: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L61: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L73: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 48 --> 60
    line [49, 50, 53, 54, 55, 56, 57, 59, 59]
```

2026-12-03 49 → 2027-01-01 59（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `da267b8a3e56` · [字段定义](../../DATASET.md)*
