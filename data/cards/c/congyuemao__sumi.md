# congyuemao/sumi

⭐ 4 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/congyuemao/sumi) · [官网](https://congyuemao.github.io/sumi/) · 个人维护 · 中文 README

**带 SAI 2 风格工作流的 Windows 绘画软件，AI 可通过 MCP 持笔作画**

用 Rust 编写的 Windows 绘画程序，提供 SAI 2 风格的面板、笔刷设置与快捷键，读写 .sai2 文件并支持 SAI Ver.1、PSD/PSB 导入导出。内置 MCP 服务器（77 个工具），MCP 客户端可创建画布、绘制笔画、管理图层与读写文件，支持独立画布或 attach 到用户窗口实时作画，最多 4 个 AI 客户端且各客户端撤销独立。单 zip 约 20 MB 免安装，无账号、无遥测，逐步落盘日志实现崩溃后恢复撤销历史。仅支持 64 位 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，77 个工具供 AI 客户端作画与管理图层
- 读写 .sai2、导入导出 PSD/PSB，支持崩溃后恢复撤销历史
- 独立画布与 attach 实时作画两种模式，最多 4 个 AI 客户端
- 约 20 MB 单文件免安装，无账号无遥测不联网

## 适用场景

- 让 Claude Desktop 等客户端通过 MCP 在画布上逐笔作画
- 从 SAI 迁移继续使用 .sai2 文件与熟悉的工作流
- 在常用绘画软件中获得 AI 实时协作图层

## 场景标签

 · 领域:数字绘画/创意工具

## 证据(README 行号)

> L29: A built-in MCP server with 77 tools lets AI assistants make canvases, paint strokes, manage layers and read and wri
> L12: MCP built in

## 星数曲线

```mermaid
xychart-beta
    title "congyuemao/sumi 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `31f4d884016c` · [字段定义](../../DATASET.md)*
