# wudahua/MCP_CREO_MechDog

⭐ 46 · C · MIT · 推送 2026-12-08 · [GitHub](https://github.com/wudahua/MCP_CREO_MechDog) · 个人维护 · 中文 README

**让 AI 客户端通过 MCP 在 Creo 中生成参数化模型**

运行于 Windows 本机的 stdio MCP 服务，把 Creo 官方 C/C++ Toolkit 封装为约 120 个公开工具，供 Claude Desktop、Cursor、WorkBuddy 等支持 MCP 的 AI 客户端调用，从一句需求生成带草图、尺寸、约束与特征树的 .prt/.asm 文件。每次修改后保存重载回读校验，带 revision 保护与失败回滚；需自备 Creo 9/10/12、Toolkit SDK 与 PTC 许可，几何计算在 Creo 进程内完成，不上传模型。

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

- 120 个公开 MCP 工具：草图、拉伸、旋转、孔、钣金、装配、工程图、放样、翼型
- 保存即校验：保存后重载并比对特征、尺寸、体积与参数
- revision 保护与失败自动回滚，旧请求不改坏模型
- 几何计算全在 Creo 进程内，不执行任意命令、不上传模型

## 适用场景

- 让 AI 客户端按一句话需求生成可编辑的原生 Creo 特征树
- 重复性参数化建模与批量零件生成
- 接管已有模型继续修改尺寸与参数
- 装配与工程图等流程的 AI 驱动自动化

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: MCP_CREO_MechDog 是运行在你自己 Windows 电脑上的本地 MCP 服务（stdio）。它把 Creo 官方 C/C++ Toolkit 封装成公开工具（数量以 `creo_capabilities` 的 `to
> L7: > 让 AI 客户端通过 MCP，直接在 Creo Parametric 里创建**原生可编辑的参数化特征**——不是导出网格，也不是脚本模拟。

## 星数曲线

```mermaid
xychart-beta
    title "wudahua/MCP_CREO_MechDog 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 18 --> 47
    line [20, 24, 25, 27, 29, 30, 31, 32, 34, 35, 39, 42, 43, 45, 45]
```

2026-11-08 20 → 2026-12-08 45（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d948155b6ab6` · [字段定义](../../DATASET.md)*
