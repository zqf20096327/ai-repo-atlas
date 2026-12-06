# BareNative/WebFront

⭐ 50 · C++ · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 个人维护

**为 C++23 应用提供响应式 UI 的 header-only 框架，支持 agent 驱动开发**

Header-only 的 C++23 UI 框架：应用逻辑保留在 C++，界面用 TypeScript/React 编写，最终嵌入单个可执行文件，可在原生窗口（WebView2/WKWebView/WebKitGTK）或系统浏览器中离线运行。内置开发者环境（wf 命令：create/dev/check/test/embed），通过 MCP 使编码 agent 可创建、预览、测试并嵌入 UI。数值数据经二进制 WebSocket 桥以类型化数组传输，支持宿主程序保留 CUDA 工作负载。要求 C++23 编译器（GCC 13 起步）与浏览器；Jetson Orin Nano Super 8GB 完成板级验证。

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
- 应用可充当 MCP 服务器，编码 agent 可执行 wf create/preview/check/test/embed
- 类型化数组与打包 bitset 经二进制 WebSocket 桥直传，不经 JSON/base64
- 桌面三平台 CI 与 Jetson Orin Nano 板级验证，CUDA 检测自动

## 适用场景

- 给已有 C++ 软件（含 SIMD/CUDA 工作负载）添加图形界面
- 让编码 agent 通过 MCP 全流程开发与测试 C++ 应用的 UI
- 为嵌入式/无头设备打包离线运行的图形应用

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
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-02 49 → 2026-12-06 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `71c44defc61a` · [字段定义](../../DATASET.md)*
