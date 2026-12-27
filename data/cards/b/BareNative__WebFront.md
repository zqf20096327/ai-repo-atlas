# BareNative/WebFront

⭐ 56 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护

**为 C++23 应用生成原生/浏览器 UI 的 header-only 框架**

Header-only 的 C++23 UI 库：应用逻辑留在 C++，界面用 TypeScript/React/浏览器兼容包构建，最终嵌入为单个可执行文件，可在原生窗口（WebView2/WKWebView/WebKitGTK）、系统浏览器或 Android WebView 中运行。引擎保持自身 GPU 线程与 Vulkan/Metal 渲染，页面与场景经二进制 WebSocket 桥通信。通过 MCP 向编码 Agent 提供创建、预览、类型检查、测试与嵌入的完整工作流，开发者环境以 SHA-512 校验并锁定依赖版本，不依赖 Node.js/npm。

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

- Header-only C++23，无 Node.js/npm 依赖，产物为单个自包含可执行文件
- 通过 MCP 让编码 Agent 创建、预览、类型检查、测试并嵌入 UI
- 二进制 WebSocket 桥直接传输数值数组/标准容器，无 JSON/base64 转换
- CI 覆盖 Windows/macOS/Linux/aarch64/Jetson Orin/Android/iOS 模拟器

## 适用场景

- 给现有 C++ 软件（事件循环/线程/SIMD 或 CUDA 负载）加现代化界面
- 让编码 Agent 用自然语言描述并代建 React UI，再嵌入可执行文件
- 为嵌入式和无头设备提供浏览器访问的界面
- 在应用窗口内以原生 GPU 速度渲染自有的 Vulkan/Metal 场景

## 场景标签

 · 领域:开发者工具/C++ UI 框架

## 证据(README 行号)

> L61: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L49: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,
> L97: Designed to follow standard C++ across platforms, the core uses standard facilities and a replaceable networking pr

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 48 --> 57
    line [49, 50, 53, 54, 55, 56, 56]
```

2026-12-02 49 → 2026-12-27 56（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `49dee3b901a9` · [字段定义](../../DATASET.md)*
