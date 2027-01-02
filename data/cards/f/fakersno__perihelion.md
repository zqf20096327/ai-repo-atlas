# fakersno/perihelion

⭐ 83 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fakersno/perihelion) · 个人维护 · 中文 README

**给游戏与 AI 研究者的确定性程序化星球生成管线**

运行在 Unreal Engine 5.8 上的程序化星球生成管线（PCG）：离线 Python 工具用立方球网格、水文侵蚀（Priority-Flood + D8 + stream-power）、FFT 海洋等确定性求解器生成高度场、地貌掩码与预览图，编辑器侧 Python 脚本再将其构建为地形分块、材质、海洋与关卡，底层由仓库内最小 UE C++ 模块支持。面向需要可控、可复现、可数值校验内容生成的游戏开发与大模型研究场景；README 说明其可作为 LLM 输出世界规格后的执行后端与配对数据来源，但模型接入层需自行搭建。离线工具不依赖 UE，构建游玩需编译 UE 工程并自备 Content 资产。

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

- 确定性 PCG 管线：参数化世界规格输入，输出可复现、可局部重生成的地形/海洋/材质/关卡
- 全星球水文侵蚀求解：Priority-Flood 填洼、D8 汇流、隐式 stream-power 下切
- 基于 Tessendorf 风浪谱的 FFT 海洋与离线烘焙法线/波浪贴图
- 离线地形工具独立于 Unreal Engine 运行，CLI/Python 模块可被工具调用编排

## 适用场景

- 为太阳系探索类游戏批量生成可复现的星球地形与关卡资产
- 把管线作为 LLM Agent 的工具后端，执行其生成的世界规格并回读校验指标
- 批量产出带真值标签（高度、坡度、气候掩码）的星球数据用于模型评测
- 调整种子与地质气候参数，快速迭代对比多种地貌方案

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: > 一套面向 AI / 大模型 Agent 工作流的**确定性 PCG（Procedural Content Generation）管线**。
> L100: |**工具化接口**|管线脚本是确定性 CLI / Python 模块，可重复执行|可被 LLM Planner 通过工具调用编排：生成世界规格 → 调用生成器 → 读取预览与指标 → 修正参数|
> L20: > 由当前对话里的多模态 AI 负责理解描述、看图选稿和修改设计。生成器在本地校验 JSON、烘焙地形、生成预览并可调用 UE 拍摄。仓库不含模型权重、推理服务或训练代码。

## 星数曲线

```mermaid
xychart-beta
    title "fakersno/perihelion 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2027-01-01 83 → 2027-01-02 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `aa331294072a` · [字段定义](../../DATASET.md)*
