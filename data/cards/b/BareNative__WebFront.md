# BareNative/WebFront

⭐ 55 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**C++23 头文件 UI 框架：用 TypeScript/React 界面驱动桌面与嵌入式 C++ 程序**

Header-only 的 C++23 UI 框架：应用逻辑保留在 C++，界面用 TypeScript、React 与浏览器兼容包构建，最终将 UI 资产嵌入可执行文件，可在本地窗口或浏览器中离线运行，支持 Windows/macOS/Linux/ARM64/Jetson 目标。内置开发者环境（wf 命令：构建、预览、类型检查、Jasmine 测试），可通过 MCP 由编码 agent 驱动；数据经二进制 WebSocket 桥传输，支持 Vulkan/Metal 原生渲染与 CUDA 工作负载。不依赖 Node.js/npm，无独立运行时；GCC 13 为尽力支持的最低版本。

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

- Header-only C++23，UI 嵌入后生成单个自包含可执行文件
- 开发者环境可通过 MCP 由编码 agent 驱动构建/预览/测试流程
- 二进制 WebSocket 桥直接传类型化数据，无需 JSON/base64 转换
- 支持 Vulkan/Metal 原生 GPU 渲染与 Jetson Orin 上 CUDA 示例

## 适用场景

- 给已有 C++/CUDA 程序加一个反应式 Web 界面
- 在 Jetson 等嵌入式或无头设备上通过浏览器操作设备控制程序
- 让编码 agent 通过 MCP 参与界面开发与测试流程

## 场景标签

 · 领域:开发者工具/C++ UI 框架

## 证据(README 行号)

> L14: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L24: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit
> L50: **Keep CUDA in your C++ application, including on NVIDIA Jetson Orin Nano.** WebFront does not prescribe the comput

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 48 --> 56
    line [49, 50, 53, 54, 55, 55]
```

2026-12-02 49 → 2026-12-19 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4a4d7ac2ddb1` · [字段定义](../../DATASET.md)*
