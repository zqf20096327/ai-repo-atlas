# wudahua/MCP_CREO_MechDog

⭐ 81 · C · MIT · 推送 2026-12-21 · [GitHub](https://github.com/wudahua/MCP_CREO_MechDog) · 个人维护 · 中文 README

**让 AI 客户端经 MCP 直接在 Creo 中参数化建模的服务**

本地运行的 stdio MCP 服务，将 PTC Creo 官方 C/C++ Toolkit 封装为 130 个工具，供 WorkBuddy、Claude Desktop、Cursor 等 AI 客户端以自然语言生成带草图、尺寸、约束与特征树的原生 .prt/.asm 文件。每次修改后自动保存、重载并核对特征与体积；内置 revision 保护与失败回滚。需 Windows x64、Creo 9/10/12 及对应 Toolkit SDK、MSVC 编译器与 PTC 许可；串行单通道执行，不支持排队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Creo 官方 C/C++ Toolkit，生成原生可编辑特征树
- 保存后自动重载回读，核对特征、尺寸、体积与参数
- 内置 revision 保护、执行入口守卫与失败自动回滚
- 仓库自带面向 AI 客户端的 creo-modeling 建模 skill 手册

## 适用场景

- 参数化零件快速建模与批量改尺寸出变体
- AI 驱动的草图→实体/钣金→装配→工程图工作流
- 接管已有 Creo 模型继续修改

## 场景标签

 · 领域:机械 CAD / AI 工具链

## 证据(README 行号)

> L9: **MCP_CREO_MechDog** 是由 **机械狗社区** 发起并开源的本地 MCP 服务（stdio）。它把 PTC Creo 官方 C/C++ Pro/TOOLKIT 封装成标准工具（当前 130 个公开工具，完整清单以
> L43: |CAD 与 SDK|Creo Parametric 9 / 10 / 12 及**对应版本的 Toolkit C/C++ SDK**（Creo 11 / 13 也可按同样方式适配，详见 Issue #26）|
> L44: |C++ 编译器|Visual Studio C++ Build Tools（含 MSVC x64 与 Windows SDK）|

## 星数曲线

```mermaid
xychart-beta
    title "wudahua/MCP_CREO_MechDog 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 26 --> 86
    line [31, 32, 34, 35, 39, 42, 43, 45, 46, 48, 51, 53, 54, 56, 61, 62, 71, 72, 74, 77, 81]
```

2026-11-23 31 → 2026-12-22 81（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2243cd0d445f` · [字段定义](../../DATASET.md)*
