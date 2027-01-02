# BareNative/WebFront

⭐ 60 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**给 C++ 应用提供原生窗口 + TypeScript/React UI 的 header-only 库**

Header-only 的 C++23 UI 框架：应用在原生窗口（系统自带 WebView2/WKWebView/WebKitGTK）中运行，界面用 TypeScript、React 等 Web 技术编写，引擎以 Vulkan/Metal 直接绘制场景，帧不经过桥接编码。通过 wf 工具编译并锁定 UI 依赖版本，最终嵌入为单个可执行文件，无需 Node.js/npm。面向需要现代界面的 C++ 桌面、嵌入式与 headless 开发者，另经 MCP 支持编码代理创建、预览、测试并嵌入界面。macOS 上页面只能置于场景旁（公共 API 保持 web view 不透明）。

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

- Header-only C++23，无 Node.js/npm 依赖，UI 资产嵌入单个可执行文件
- 引擎保持 GPU 设备与线程，帧不经桥接，页面阻塞不影响场景绘制
- 经 MCP 提供代理工作流：创建、预览、类型检查、Jasmine 测试、嵌入
- 二进制 WebSocket 桥直接传输数值数组与标准容器，免 JSON/base64 转换

## 适用场景

- 给现有 C++/Vulkan 或 Metal 引擎加一层现代透明 UI
- 为嵌入式与 headless 设备交付离线单可执行应用
- 让编码代理按自然语言描述生成并测试 C++ 应用的界面

## 场景标签

 · 领域:开发者工具/GUI 框架

## 证据(README 行号)

> L5: Not a tool for making websites: a window for your C++ application. Your engine draws in it at its own pace, with Vul
> L72: - **Header-only.** Include `<webfront/WebFront.hpp>`, link `WebFront::WebFront`, and embed the finished interface i
> L78: Coding agents already know TypeScript, CSS and React. WebFront gives them the rest of the loop through MCP: create,

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 49 --> 60
    line [50, 53, 54, 55, 56, 57, 59, 59]
```

2026-12-04 50 → 2027-01-02 59（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `fcae9f5171a7` · [字段定义](../../DATASET.md)*
