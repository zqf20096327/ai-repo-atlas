# BareNative/WebFront

⭐ 55 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护

**给 C++ 开发者：纯头文件 C++23 UI 框架，用 TypeScript/React 写界面并支持 agent 经 MCP 构建**

一个 header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript 与 React 等浏览器兼容包编写，编译后嵌入单一可执行文件，可在原生窗口或浏览器中运行，桌面与嵌入式/无头设备均覆盖。机制上引擎保留自己的 GPU 线程与 Vulkan/Metal 场景，页面通过二进制 WebSocket 桥收发类型化数据；内置 `wf` 开发者环境负责构建、预览、类型检查与测试，并通过 MCP 让编码 agent 驱动同一工作流。编译器最低要求 GCC 13（best-effort）。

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

- Header-only C++23 库，无 Node.js/npm 依赖，界面嵌入单一可执行文件
- 经 MCP 供编码 agent 创建、预览、类型检查、测试并嵌入界面
- 引擎在原生窗口以 GPU 速度渲染，页面经二进制 WebSocket 桥交换类型化数据，不经 JSON 转换
- 覆盖 Windows/macOS/Linux/iOS 模拟器/Linux ARM64 与 NVIDIA Jetson

## 适用场景

- 给现有 C++ 软件（含 CUDA 工作负载）加一层现代 Web 界面
- 为桌面与嵌入式设备（如 Jetson）构建离线单可执行应用
- 让编码 agent 通过 MCP 代为生成并测试 UI
- 在原生窗口上叠加透明 React 界面渲染自有 Vulkan/Metal 场景

## 场景标签

 · 领域:开发者工具/C++ GUI 框架

## 证据(README 行号)

> L48: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L60: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L72: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 48 --> 56
    line [49, 50, 53, 54, 55, 55]
```

2026-12-02 49 → 2026-12-20 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5bcd74959b1b` · [字段定义](../../DATASET.md)*
