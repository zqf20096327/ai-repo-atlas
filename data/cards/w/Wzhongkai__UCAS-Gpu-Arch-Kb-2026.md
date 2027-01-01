# Wzhongkai/UCAS-Gpu-Arch-Kb-2026

⭐ 8 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Wzhongkai/UCAS-Gpu-Arch-Kb-2026) · 个人维护 · 中文 README

**为国科大 GPU 架构课程提供离线混合 RAG 问答与解题验算**

跨平台离线混合 RAG 知识库，检索 7,554 条课程切片（课件、考点、Ascend C 语法模板与原子事实卡片），采用词法+向量 RRF 混合检索。对 12 类 GPU 架构计算题走纯 Python 流程验算层，多选题经两阶段定向复核。默认本地 Qwen3-4B（8K 上下文，llama.cpp 运行时），零外置 API；也可选配 Antigravity/Codex/DeepSeek 在线路由。克隆后由 run.py 一键配置，浏览器访问本地 Web 界面。README 自述盲测成绩仅反映该课程复习语境，非开放域能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7,554 条向量化切片的离线混合检索（Lexical + Qwen3-Embedding RRF）
- 12 类计算题的确定性流程验算层，经 llama.cpp json_schema 绑定选项
- 多选题两阶段定向复核，可经 --no-audit 关闭
- Windows Vulkan / macOS Metal / CPU 自动识别，硬件加速可选

## 适用场景

- 离线复习国科大 GPU 架构课程的概念与计算题
- 核对多选题答案并点击引用溯源到课件
- Ascend C / CUDA 代码阅读题的模板化辅助作答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L4: 仅用 **纯本地 `Qwen3-4B-Instruct-2507-Q4_K_M`（8K 上下文）** + 混合向量检索 + 规则/流程精确验算层 + 两阶段多选定向复核，零外置 API 即可实现高精度概念问答、公式/计算题验算、多选
> L12: 2. **解题流程检索与约束验算层（Procedure RAG + `llama.cpp` Native `json_schema`）**

## 星数曲线

```mermaid
xychart-beta
    title "Wzhongkai/UCAS-Gpu-Arch-Kb-2026 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-24 6 → 2027-01-01 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a681d3529eeb` · [字段定义](../../DATASET.md)*
