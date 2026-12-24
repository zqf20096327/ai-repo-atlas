# BareNative/WebFront

⭐ 55 · C++ · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护

**面向 C++23 的 header-only UI 框架，支持 agent 经 MCP 构建 UI**

一个 header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 等浏览器兼容包编写，编译为单一可执行文件；桌面显示原生窗口（WebView2/WKWebView/WebKitGTK，可选 CEF），无 GPU 引擎或嵌入式场景可经浏览器运行。不用 Node.js/npm，依赖版本锁定并嵌入。开发环境提供 wf 工具、类型检查、Jasmine 测试，并通过 MCP 暴露给编码 agent，使其可创建、预览、测试并嵌入界面。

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

- header-only C++23 库，无需 Node.js/npm，产物为单个可执行文件
- 通过 MCP 让编码 agent 创建、预览、测试并嵌入 UI
- Vulkan/Metal 场景与网页界面同窗口共存，像素不经桥传输
- 二进制 WebSocket 桥直接传输类型化数据，无需 JSON/base64

## 适用场景

- 给现有 C++ 软件加现代响应式界面
- 让编码 agent 通过一句话描述生成并预览 UI
- 为嵌入式和无头设备经浏览器提供界面
- 在应用窗口内原生渲染 Vulkan/Metal 场景

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L49: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L61: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L63: Your application can open its own development environment with `app.bootstrap("developer")`. In that window, `wf` b

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 48 --> 56
    line [49, 50, 53, 54, 55, 55]
```

2026-12-02 49 → 2026-12-24 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `33a8c02ded12` · [字段定义](../../DATASET.md)*
