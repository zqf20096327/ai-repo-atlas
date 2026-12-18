# czg1225/PEAR-Go

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/czg1225/PEAR-Go) · 组织维护

**高效训练机器人使用 agent 的研究代码：RL 后训练 VLM 控制机械臂**

新加坡国立大学团队的论文配套仓库，发布 PEAR-Go-27B-LIBERO 模型（Qwen3.8-27B 基座经强化学习训练，直接输出 Franka 机械臂动作）与 LIBERO-Atomic 数据集（12,492 个原子任务）。围绕降低 RL 后训练成本提出三项机制：原子任务训练（按夹爪动作切分演示并从多个起始状态练习）、思考额度奖励（TAR）与动作感知上下文丢弃（ACD）。提供一键安装脚本、三阶段训练脚本与 LIBERO/LIBERO-PRO/LIBERO-Plus/RoboLab-120 基准评测脚本。训练需 8 或 16 张 B200 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布 27B 视觉-语言模型 PEAR-Go-27B-LIBERO（Apache-2.0）与 LIBERO-Atomic 数据集（CC BY 4.0）
- 三项可复用方法模块：Atomic-Task Training、TAR、ACD
- 一条命令安装全部环境，一条命令训练/评测，版本全部锁定
- ACD 以单文件 acd.py 提供给任意对接 OpenAI 兼容服务器的 agent 使用

## 适用场景

- 在 LIBERO 系列基准上评测和复现机器人使用 agent
- 在自己的机器人任务上做 RL 后训练并控制训练成本
- 将 ACD 上下文裁剪方案移植到自己的 agent 项目

## 场景标签

`强化学习` `多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L51: A robot-use agent is a general reasoning model that controls a robot directly. In each turn it gets the state of th
> L73: A 27B vision-language model that controls a Franka arm directly. It is the final model of the three training stages
> L92: git clone https://github.com/czg1225/PEAR-Go.git && cd PEAR-Go


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `263e2691c111` · [字段定义](../../DATASET.md)*
