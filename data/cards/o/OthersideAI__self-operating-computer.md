# OthersideAI/self-operating-computer

⭐ 10,344 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OthersideAI/self-operating-computer) · [官网](https://www.hyperwriteai.com/self-operating-computer) · 组织维护

**让多模态模型接管鼠标键盘自动操作电脑的 agent 框架**

开源的 computer-use 框架：模型读取屏幕截图，自行决定鼠标点击与键盘输入序列以达成目标，与人类操作员的输入输出方式一致。支持多种多模态模型后端，提供语音目标输入、OCR 坐标映射与 Set-of-Mark 视觉定位等模式；SoM 模式内置 YOLOv8 按钮检测权重，用户可替换自训权重。以 pip 安装，运行时需授予终端屏幕录制与辅助功能权限，兼容 macOS、Windows 和带 X server 的 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以截图—决策—执行的循环让模型控制鼠标与键盘
- 集成 GPT-4o、o1、Gemini Pro Vision、Claude 3、Qwen-VL、LLaVa 等多模态模型
- OCR 模式生成可点击元素哈希表，按文本定位坐标
- SoM 提示模式内置 YOLOv8 按钮检测权重且可替换

## 适用场景

- 让多模态模型代替人工完成桌面 GUI 操作流程
- 本地用 Ollama 跑 LLaVA 实验 computer-use
- 测试不同多模态模型操作电脑的表现

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A framework to enable multimodal models to operate a computer.
> L9: - **Integration**: Currently integrated with **GPT-4o, GPT-4.1, o1, Gemini Pro Vision, Claude 3, Qwen-VL and LLaVa.*
> L31: pip install self-operating-computer

## 星数曲线

```mermaid
xychart-beta
    title "OthersideAI/self-operating-computer 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10323 --> 10344
    line [10324, 10326, 10327, 10332, 10334, 10335, 10336, 10341, 10343, 10343]
```

2026-12-21 10,324 → 2027-01-02 10,343（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `27f9a578557c` · [字段定义](../../DATASET.md)*
