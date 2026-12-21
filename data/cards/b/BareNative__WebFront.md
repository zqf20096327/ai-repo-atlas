# BareNative/WebFront

⭐ 55 · C++ · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**C++23 的 header-only GUI 库：TypeScript/React 界面运行于原生窗口或浏览器**

面向 C++ 开发者的 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 编写，最终嵌入为单一可执行文件，可运行在桌面原生窗口、系统浏览器或无头/嵌入式设备上，无需 Node.js 或 npm。引擎保持自有 GPU 线程与帧率，页面与场景间经二进制 WebSocket 桥传递类型化数据。内置 wf 开发者环境负责构建、类型检查、Jasmine 测试与依赖锁定，并经 MCP 提供 agent 工作流：创建、预览、检查、测试、嵌入。平台覆盖 Windows/macOS/Linux/iOS/Android/Jetson，各平台验证范围不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Header-only C++23 库，无需 Node.js/npm，成品嵌入单一可执行文件
- 经 MCP 的工作流：coding agent 可创建、预览、类型检查、测试并嵌入 UI
- 原生 GPU 渲染与二进制 WebSocket 桥（无 JSON/base64 转换）
- 支持 Windows/macOS/Linux/iOS/Android/Linux ARM64/NVIDIA Jetson 目标

## 适用场景

- 给现有 C++ 程序（含 CUDA/SIMD 工作负载）加现代化界面
- 为嵌入式与无头设备构建浏览器访问的界面
- 用 coding agent 以自然语言描述并生成 React UI

## 场景标签

 · 领域:开发工具/GUI 框架

## 证据(README 行号)

> L60: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L48: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L94: Designed to follow standard C++ across platforms, the core uses standard facilities and a replaceable networking pr

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 48 --> 56
    line [49, 50, 53, 54, 55, 55]
```

2026-12-02 49 → 2026-12-21 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b99dd9773c29` · [字段定义](../../DATASET.md)*
