# JatinRawal30/Cognify-AI

⭐ 5 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/JatinRawal30/Cognify-AI) · 个人维护

**面向求职者的浏览器内 AI 编程面试模拟平台**

在浏览器中运行完整技术面试：平台监听编辑器遥测并生成实时卡壳评分，由启发式+快速模型+主模型三级门控决定何时以引导式提问介入（不给答案），代码在加固的 Docker 一次性容器中执行（网络隔离、资源限制、双超时），结束后由主模型产出面向招聘团队的评估报告（总结/优劣势/评级），并记录提示词注入防护与粘贴/切页等诚信信号。Gemini 可选，缺失时降级为启发式与提示模板。需 Node 22.9+、MongoDB、Redis、Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级卡壳检测：启发式打分→快速模型复核→面试官模型介入，45 分钟面试约 5-10 次 LLM 调用
- 加固沙箱：每次运行一次性 Docker 容器，--network=none、256MB 内存、只读根文件系统、双超时
- 支持 Python、JavaScript、Java、C、C++ 五种语言的题目与沙箱执行
- 刷新令牌轮换与重用检测的认证机制，LLM 不可用时全链路降级

## 适用场景

- 求职前模拟有真实面试官观感的技术面试
- 练习在限时多题的流程下应对算法题
- 获取反映解题过程（而非仅通过/失败）的评估反馈

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Cognify runs a full technical interview in the browser. It notices when you're stuck, asks the question a good inter
> L203: |**AI**|Google Gemini REST API: a fast model for stuck detection, a main model for the interviewer and evaluation,
> L217: |Gemini API key|Optional. Without it the app still runs, using heuristics and hint templates|

## 星数曲线

```mermaid
xychart-beta
    title "JatinRawal30/Cognify-AI 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-16 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cffa30ff492f` · [字段定义](../../DATASET.md)*
