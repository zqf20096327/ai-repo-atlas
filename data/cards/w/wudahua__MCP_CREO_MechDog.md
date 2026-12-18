# wudahua/MCP_CREO_MechDog

⭐ 71 · C · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wudahua/MCP_CREO_MechDog) · 个人维护 · 中文 README

**MCP 服务：让 AI 客户端直接在 Creo 中参数化建模**

运行于本机 Windows 的本地 stdio MCP 服务，将 Creo 官方 C/C++ Toolkit 封装为 120 个公开工具，供 Claude Desktop、Cursor 等支持 MCP 的 AI 客户端调用，从一句需求生成带草图、尺寸、约束与特征树的原生可编辑 .prt/.asm。每次修改后保存、重载并比对特征与尺寸；提供 revision 保护与失败回滚。要求真实 Creo 9/10/12 及 Toolkit SDK、MSVC 构建工具与 PTC 许可，不覆盖自由曲面与专业模块。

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

- 封装 Creo 官方 Toolkit 为 120 个 MCP 工具（以 creo_capabilities 返回为准）
- 保存即校验：保存后重载比对特征、尺寸、体积与参数
- revision 保护、失败自动回滚，几何计算全在 Creo 进程内
- 覆盖草图、拉伸、旋转、孔、钣金、装配、工程图、放样与翼型

## 适用场景

- 让 Claude Desktop/Cursor 一句话生成可编辑的参数化零件
- 批量生成与修改零件、装配等重复性建模任务
- 接管已有 Creo 模型继续做参数化修改

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: MCP_CREO_MechDog 是运行在你自己 Windows 电脑上的本地 MCP 服务（stdio）。它把 Creo 官方 C/C++ Toolkit 封装成公开工具（数量以 `creo_capabilities` 的 `to
> L7: > 让 AI 客户端通过 MCP，直接在 Creo Parametric 里创建**原生可编辑的参数化特征**——不是导出网格，也不是脚本模拟。

## 星数曲线

```mermaid
xychart-beta
    title "wudahua/MCP_CREO_MechDog 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 25 --> 75
    line [29, 30, 31, 32, 34, 35, 39, 42, 43, 45, 46, 48, 51, 53, 54, 56, 61, 62, 71]
```

2026-11-19 29 → 2026-12-18 71（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f7042aa1e57b` · [字段定义](../../DATASET.md)*
