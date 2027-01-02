# abysschaos/lohnaz-trainer

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/abysschaos/lohnaz-trainer) · [官网](https://github.com/abysschaos/lohnaz-trainer/releases/latest) · 个人维护 · 中文 README

**面向个人训练者的多引擎本地/Kaggle LoRA 训练控制台**

基于 KohakuMossTrainer 与 Fizgig 两个上游训练引擎构建的图形化训练控制台，覆盖 MOSS-Image (5B)、Anima (2B)、Krea 2 (12.9B) 三个模型家族的 LoRA/LoKr 训练。提供按引擎物理隔离的 venv 环境、断点续传下载、按显存分档的参数预设、图集体检，以及本地 Windows 桌面与 Kaggle 云端双轨运行路径；通过 CLI 脚本可分别执行本地与云端训练编排。Windows 提供 Releases 安装包，亦可从源码编译启动器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 二维 (model_family, engine_id) 引擎注册表，一键切换 MOSS-Image/Anima/Krea 2
- 每引擎独立 venv 物理隔离环境，自动按 nvidia-smi 匹配 CUDA wheel
- 全链路 .part 断点续传下载与可视化进度条
- Kaggle 单卡/双卡 T4 云端训练与本地 GUI 遥控

## 适用场景

- 在消费级显卡（6-24GB 显存）上本地训练图像模型 LoRA
- 利用 Kaggle 免费 T4 双卡完成云端训练并拉回成品
- 在同一控制台管理多个模型家族与训练引擎的任务档案

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L9: > 面向 **OpenMOSS MOSS-Image (5B)**、**CircleStone Labs Anima (2B)** 与 **Krea 2 (12.9B MMDiT)** 的多引擎、双轨（Windows 本地消费级显卡
> L15: - **二维插件化引擎注册表**：以 `(model_family, engine_id)` 解耦管理模型家族与训练引擎，支持在总工作台一键切换 `MOSS-Image / Kohaku`、`Anima / Fizgig`、`Kr
> L93: - **M4（已完成）**：新增单文件自包含 `train_fizgig_cloud.py` 与 `core/kaggle_bridge.py` 双引擎路由，打通 Kaggle 双卡 T4 / 单卡云端闭环。

## 星数曲线

```mermaid
xychart-beta
    title "abysschaos/lohnaz-trainer 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-26 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `801a88c3d2c3` · [字段定义](../../DATASET.md)*
