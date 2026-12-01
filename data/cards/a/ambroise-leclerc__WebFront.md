# ambroise-leclerc/WebFront

⭐ 47 · C++ · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ambroise-leclerc/WebFront) · [官网](www.webfront.fr) · 个人维护

**给 C++ 开发者提供基于 TypeScript/React 的反应式 GUI 框架**

Header-only 的 C++23 UI 库：应用逻辑留在 C++，界面用 TypeScript/React 编写，通过内嵌 WebView 或系统浏览器呈现，最终产物为单个可执行文件。内置开发者环境（wf 工具链）负责构建、类型检查与 Jasmine 测试，无需 Node.js/npm。应用可经 MCP 成为服务器，让编码 agent 检查、预览并操作运行中的界面；另支持 C++ 状态实时查看、类型化数组二进制桥接与依赖锁定。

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

- Header-only C++23 库，编译为单一可执行文件，无需 Node.js/npm
- 应用可经 MCP 成为服务器，让编码 agent 调用 wf 工作流
- 类型化数组与 packed bitset 经二进制 WebSocket 桥传输，不经 JSON/base64
- 支持 Windows/macOS/Linux/ARM64 及 NVIDIA Jetson 部署

## 适用场景

- 给已有 C++ 软件（事件循环、CUDA 负载）添加 UI
- 在嵌入式/无头设备上通过浏览器展示 C++ 应用的界面
- 用编码 agent 驱动 wf 工具链开发与测试界面

## 场景标签

 · 领域:开发工具/GUI 框架

## 证据(README 行号)

> L14: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L24: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit
> L43: Designed to follow standard C++ across platforms, the core uses standard facilities and a replaceable networking pr

## 星数曲线

```mermaid
xychart-beta
    title "ambroise-leclerc/WebFront 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-19", "2026-11-26", "2026-12-01"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-10-29 45 → 2026-12-01 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `5ab01b2d32a8` · [字段定义](../../DATASET.md)*
