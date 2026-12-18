# shouzhuoshouzhuo/FloatTrip

⭐ 85 · Python · 推送 2026-12-16 · [GitHub](https://github.com/shouzhuoshouzhuo/FloatTrip) · 个人维护 · 中文 README

**对话式旅行规划 Agent：生成可继续修改的逐日行程**

基于 FastAPI、LangGraph、React 与 OR-Tools 构建的旅行规划应用：对话 Agent 澄清需求并维护 Planning Brief，调用高德 POI 与天气数据，由优化器完成选点、排序与排程，生成逐日行程并支持拖拽编辑、跨日调整与撤销重做。内置长期旅行记忆，可保存、编辑偏好供下次规划使用。任务通过 Runtime 持久化，支持排队、SSE 回放、取消与重试。运行需自备 DeepSeek 或豆包的 API Key 与高德 Web 服务 Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 主 Agent + LangGraph 子图，新规划与行程修改分离处理
- 高德 POI 与天气数据 + OR-Tools CP-SAT 优化器排程，含独立质量检查
- 长期旅行记忆管理，偏好可查看、编辑或删除
- Runtime 持久化任务状态，SSE 回放进度，支持取消与重试

## 适用场景

- 输入一句旅行想法，生成对照高德地图路线的逐日行程
- 对已有行程继续对话修改或手动拖拽调整
- 积累旅行偏好画像，延续到下一次规划

## 场景标签

 · 领域:旅行/生活服务

## 证据(README 行号)

> L7: 对话 Agent 理解需求，真实 POI 提供地点依据，约束求解编排行程。
> L116: 默认对话入口使用 **ReAct 主 Agent**，负责澄清需求、维护简报和选择受控工具。新规划与修改使用不同的 LangGraph 子图：
> L149: |模型接入|DeepSeek / 豆包，支持环境变量配置|

## 星数曲线

```mermaid
xychart-beta
    title "shouzhuoshouzhuo/FloatTrip 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 79 --> 89
    line [80, 81, 82, 84, 85, 87, 88, 85, 85]
```

2026-11-19 80 → 2026-12-18 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `485fe0950c8e` · [字段定义](../../DATASET.md)*
