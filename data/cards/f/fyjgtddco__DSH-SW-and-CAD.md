# fyjgtddco/DSH-SW-and-CAD

⭐ 95 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fyjgtddco/DSH-SW-and-CAD) · [官网](https://space.bilibili.com/3537104783018949?spm_id_from=333.1007.0.0) · 个人维护 · 中文 README

**面向 SolidWorks 机械设计的 DeepSeek Harness 工程模式预设**

面向 CAD / SolidWorks 机械设计的 DeepSeek Harness（0.2.x）Agent 预设，以从需求到出图交付为目标：需求访谈 → 三维建模 → 有限元校核 → 工程图输出，关键闸门以 Python 脚本强制执行。通过 win32com 驱动 SolidWorks 建模，内置纯 Python/numpy 有限元与疲劳校核，支持多子代理并行建模与 SW 进程监控排队，凭据由宿主进程 HMAC 签名防伪造。仅支持 Windows，需本地 SolidWorks 与 Python 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Python win32com 驱动 SolidWorks 2018~2025 建模与出图
- 纯 Python + numpy 有限元（2D CST / 3D CTE）与疲劳寿命校核，可选 Gmsh/CalculiX 等后端
- 多子代理分房间并行建模，SW 使用权由外部监控器 FIFO 排队
- 材料/物理/领域三大防线门禁，凭据宿主 HMAC-SHA256 签名、fail-closed

## 适用场景

- 从一句需求出发生成零件或装配体的 SolidWorks 模型与工程图
- 对设计方案进行有限元静力与疲劳寿命校核
- 多零件装配任务的并行子代理建模与统一验证

## 场景标签

`多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L4: > **面向 CAD / SolidWorks 机械设计的 DeepSeek Harness Agent 预设。**
> L15: |目标平台|DeepSeek Harness **0.2.x**（Electron 桌面版 / `dsh web`）|
> L55: |真的驱动 SolidWorks 建模|Python `win32com`，SW 2018 ~ 2025，单位 mm|

## 星数曲线

```mermaid
xychart-beta
    title "fyjgtddco/DSH-SW-and-CAD 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 57 --> 100
    line [60, 62, 64, 67, 68, 70, 76, 87, 93, 94, 95, 96, 97, 95, 95]
```

2026-11-19 60 → 2026-12-18 95（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `0af3c859b5be` · [字段定义](../../DATASET.md)*
