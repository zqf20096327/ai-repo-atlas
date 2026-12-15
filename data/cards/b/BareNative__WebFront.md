# BareNative/WebFront

⭐ 54 · C++ · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**C++23 header-only GUI 框架：用 TS/React 界面驱动 C++ 应用**

WebFront 是一个 header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 编写，构建产物为单个可执行文件，可在桌面原生窗口或任意浏览器中运行，面向 headless 与嵌入式设备。内置开发者环境（wf 命令行：create/dev/check/test/embed），支持 Jasmine 测试与锁定依赖（SHA-512 校验）。应用可作为 MCP 服务器，让 coding agent 按授权创建、预览、检查、测试与嵌入界面。生产构建不需 Node.js/npm、缓存或 UI 源码。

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

- Header-only C++23 库，产物为单个自包含可执行文件，可离线运行于原生窗口或浏览器
- 应用可成为 MCP 服务器，coding agent 可通过授权调用 build/preview/check/test/embed
- Typed arrays 与 packed bitsets 经二进制 WebSocket 桥传输，无需 JSON/base64 转换
- 支持保留宿主的事件循环、worker 线程与 CUDA 工作负载

## 适用场景

- 给已有 C++ 软件（含 SIMD/CUDA 计算负载）添加响应式 UI
- 在嵌入式设备（如 NVIDIA Jetson）上通过浏览器提供界面
- 让 coding agent 通过 MCP 自动化 UI 开发与测试流程

## 场景标签

 · 领域:开发者工具/C++ UI 框架

## 证据(README 行号)

> L14: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L24: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit
> L98: - **An agent runs `wf` itself, through MCP.** Do not ask a person to type the commands. In a development build, the

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 48 --> 55
    line [49, 50, 53, 54, 54]
```

2026-12-02 49 → 2026-12-15 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `701bbf13f583` · [字段定义](../../DATASET.md)*
