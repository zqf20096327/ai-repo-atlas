# embedder-dev/embedder-cli

⭐ 29 · Shell · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/embedder-dev/embedder-cli) · [官网](https://embedder.com/) · 组织维护

**给嵌入式固件工程师的 AI 代理：规划、编码、烧录并在真实硬件上验证**

Embedder 是面向嵌入式软件开发的自主 AI 代理，运行于 VS Code/Cursor/Windsurf 与终端，工作在用户现有仓库中，复用已有的编译器、构建系统、烧录器、调试器与 RTOS。它读取器件数据手册、参考手册与原理图（KiCad/Altium 等），规划变更、编写 C/C++/Rust 固件、构建烧录、在目标板上运行测试，并用 GDB、逻辑分析仪、示波器等仪器调试失败。每条结论附串口日志或仪器截图。有计划模式、逐块接受/拒绝编辑与审批模式；闪烁与擦除默认需确认。商业服务，需注册账号，企业可单租户/VPC/本地部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引器件数据手册/SVD 并引用章节，每次编辑对照 SVD 检查寄存器读写
- 解析 KiCad/Altium 等 7 种原理图格式，匹配器件与数据手册后再改驱动
- 硬件目录覆盖 600+ MCU 平台、6,000+ 外设，板外器件可自行添加数据手册
- 内置 Serial/逻辑分析仪/示波器/功耗等 Monitor 面板，支持远程 bench 与 GitHub Actions

## 适用场景

- 新板子上电调通并保存可复用的板级检查
- 依据数据手册生成外设驱动并验证正常与失败路径
- 用 GDB 与台式仪器做硬件/软件故障归因
- 固件跨 MCU、SDK 或 RTOS 迁移同时保持行为不变

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Embedder is an autonomous firmware engineer: an AI agent for embedded software
> L13: Embedder runs in VS Code, Cursor, and Windsurf, and in a terminal. It works in

## 星数曲线

```mermaid
xychart-beta
    title "embedder-dev/embedder-cli 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-24 28 → 2026-12-23 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4f452b8d8c9c` · [字段定义](../../DATASET.md)*
