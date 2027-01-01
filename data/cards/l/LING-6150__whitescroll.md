# LING-6150/whitescroll

⭐ 35 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/LING-6150/whitescroll) · [官网](https://ling-6150.github.io/whitescroll/) · 组织维护 · 中文 README

**数学/物理教学 AI 白板，学生做预测、模型生成课程与讲解**

面向课堂与自学的交互式白板：学生绘制箭头或选择答案后提交预测（如斜面摩擦方向），应用计算并展示对比结果，内置代数、串并联电路、动能等示例课程。浏览器演示版预置回复、无需安装与 API key；完整版需 Python 3.11+ 从仓库根目录运行服务器，可连接教学模型生成课程，并用 Lean 4 规则校验目标量、符号与单位，未决分歧会阻止结果输出。支持离线试用与 MCP 客户端调用绘图/计算工具。注意：托管模型会收到问题与课程内容，云图服务会收到场景描述，可能产生费用；普通文字与浮点估算无形式化证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lean 4 规则校验计算的目标量、符号与单位，未决分歧阻止输出
- 浏览器演示无需安装或 API key，含四个交互活动
- MCP 客户端可绘图、运行计算、编辑共享区域
- 支持本地模型运行（--no-model 可跳过加载本地 Qwen）

## 适用场景

- 物理课上让学生先预测摩擦力方向再核对
- 拖动参数观察二次函数两种形式的联动变化
- 调值对比电路电流与动能的计算结果
- 通过 MCP 客户端以工具调用方式操作白板

## 场景标签

 · 领域:教育/STEM 教学工具

## 证据(README 行号)

> L3: **An AI whiteboard that checks its math.** Ask about a step, change a value and compare results. In the full app, Le
> L42: For supported tasks, a second model call reads the prompt without seeing the proposed answer. Lean rules compare de
> L25: To generate lessons and ask your own questions, run these commands from the repository root with Python 3.11+ (use 

## 星数曲线

```mermaid
xychart-beta
    title "LING-6150/whitescroll 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 38
    line [5, 17, 25, 35]
```

2026-12-28 5 → 2027-01-01 35（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7d372b37b689` · [字段定义](../../DATASET.md)*
