# BareNative/WebFront

⭐ 50 · C++ · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 个人维护

**C++23 header-only GUI 框架：React UI 嵌入单个可执行文件**

header-only 的 C++23 UI 框架：应用逻辑留在 C++，界面用 TypeScript/React 构建，完成后嵌入资产生成单文件可执行程序，可在原生窗口或浏览器中离线运行，覆盖桌面、无头与嵌入式设备（含 Jetson ARM64 验证）。内置开发者环境（wf 命令：create/dev/check/test/embed），支持 MCP 协议让编码 agent 驱动构建流程并操作运行中的应用。默认浏览器路径无需链接原生 GUI 工具包，开发环境需 Node 工具但通过缓存提供，应用本身不依赖 Node.js/npm。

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

- header-only C++23，UI 资产嵌入后生成单可执行文件，支持离线运行
- 应用可通过 MCP 成为服务器，编码 agent 可检查、操作界面并调用 C++ 函数
- typed array 走二进制 WebSocket 桥，无 JSON/base64 转换
- 可在 Jetson Orin Nano 8GB 上运行，宿主代码保留 CUDA/SIMD 工作负载

## 适用场景

- 给现有 C++ 软件（含 CUDA 计算程序）添加响应式 UI
- 让编码 agent 通过 MCP 创建、预览、测试并打包 UI
- 在嵌入式/无头设备上通过浏览器交付 C++ 应用界面

## 场景标签

 · 领域:开发者工具/GUI框架

## 证据(README 行号)

> L14: WebFront is a C++ UI framework that produces modern, reactive interfaces. It is a header-only C++23 library: your a
> L24: - **Develop with a coding agent.** Let it create the UI, install packages, preview, test and embed through MCP. Wit
> L27: - **Give existing C++ software a UI.** Keep your event loop, worker threads, device control and SIMD or CUDA worklo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a6f0ca851b6c` · [字段定义](../../DATASET.md)*
