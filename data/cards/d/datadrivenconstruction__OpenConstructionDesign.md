# datadrivenconstruction/OpenConstructionDesign

⭐ 326 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**人机共用 241 工具的开源 CAD-BIM 编辑器**

开源 CAD-BIM 编辑器，提供桌面（Windows/macOS/Linux）、浏览器与 CLI 三种形态，人手绘图与 AI 代理使用同一套 241 个工具编辑同一模型。接入方式有三种：编辑器内置助手（Ctrl+J 提交请求后生成可 Apply/Reject 的草稿）、任意支持 MCP over HTTP 的客户端（带令牌鉴权、127.0.0.1 监听）、以及无 MCP 的纯脚本路径——代理写 Lua 脚本经 ddc run 构建模型并用 ddc check 校验修复。支持 IFC/XLSX 导出，许可为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置助手与外部 MCP 客户端共用同一 241 工具目录操作同一模型
- 无 MCP 路径：代理写 Lua 脚本，经 ddc run 构建、ddc check 校验并修复
- ddc tool serve 无窗口模式将项目供给代理并保存为新文件，仅监听 127.0.0.1
- 支持 IFC4/XLSX 导出与 JSON 单工具命令行调用

## 适用场景

- 用自然语言让 AI 生成或修改建筑构件，再手动微调
- 让自有 MCP 客户端代理批量执行门表、防火等级等任务
- 以 Lua 脚本+CLI 流水线自动化生成与校验模型
- 从旧图纸出发重建结构、立面与图纸清单

## 场景标签

 · 领域:建筑工程/AEC 软件

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L44: ### 1. The assistant in the editor
> L62: Any client that speaks MCP over HTTP can connect. It gets the same catalog as the built-in

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 96 --> 345
    line [116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305, 310, 311, 318, 322, 325, 325]
```

2026-12-04 116 → 2027-01-02 325（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `705de67b6296` · [字段定义](../../DATASET.md)*
