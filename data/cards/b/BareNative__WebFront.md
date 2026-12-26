# BareNative/WebFront

⭐ 56 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**给 C++ 开发者的 header-only 响应式 UI 框架，可由 LLM agent 构建**

WebFront 是一个 header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 构建，最终嵌入为单个可执行文件，可运行于桌面原生窗口（WebView2/WKWebView/WebKitGTK）或浏览器，覆盖 Windows、macOS、Linux、iOS、Android 与 Jetson。不依赖 Node.js/npm，通过 wf 工具编译并锁定 UI 依赖版本；提供 MCP 工作流，允许编码 agent 创建、预览、测试并嵌入界面；C++ 与页面间走二进制 WebSocket 桥，可流式传输原生 GPU 场景。Android 尚非受支持级别。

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

- header-only C++23，无 Node.js/npm 依赖，产物为单可执行文件
- 通过 MCP 向编码 agent 开放创建/预览/类型检查/测试/嵌入工作流
- C++↔页面二进制 WebSocket 桥，无需 JSON/base64 转换，支持取消与超时
- 桌面原生窗口叠加透明 React 界面，可呈现 Vulkan/Metal 场景

## 适用场景

- 给现有 C++/CUDA 软件加现代响应式界面
- 在 Jetson 或无头嵌入式设备上用浏览器提供 UI
- 让编码 agent 按自然语言描述生成并测试界面

## 场景标签

 · 领域:开发者工具/C++ UI 框架

## 证据(README 行号)

> L43: - **Header-only.** Include `<webfront/WebFront.hpp>`, link `WebFront::WebFront`, and embed the finished interface i
> L49: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L61: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26"]
    y-axis "stars" 48 --> 57
    line [49, 50, 53, 54, 55, 56]
```

2026-12-02 49 → 2026-12-26 56（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3aad25379176` · [字段定义](../../DATASET.md)*
