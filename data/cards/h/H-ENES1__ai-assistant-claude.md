# H-ENES1/ai-assistant-claude

⭐ 3 · HTML · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/H-ENES1/ai-assistant-claude) · [官网](https://h-enes1.github.io/ai-assistant-claude/) · 个人维护

**claude.ai 用量预测浏览器扩展：发送前预览消息将消耗的额度**

面向 claude.ai 网页版的浏览器扩展，在消息发送前预测该消息将占用的 5 小时/每周额度百分比，并在可能超限时警告；计算考虑聊天历史、附件、缓存与高峰时段。内置 12 类任务识别（规则+128 KB 逻辑回归模型）、16 主题分类（约 2600 关键词）与模型/effort 建议，支持个人校准学习与每周报告。Chromium 116+ 通过 Chrome 商店安装，Firefox 版本为预览状态；无服务器，全部在浏览器本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送前预测消息额度占用，含 80% 区间与 Monte Carlo 不确定性估计
- 任务/effort/模型建议带理由展示，👍/👎 纠正用于本地学习
- 每周报告含 7×24 热力图、最贵消息与 CSV 导出
- 10 种界面语言；个人校准数据可导出/导入

## 适用场景

- 长任务做到一半担心额度耗尽，发送前先看预测
- 判断当前消息是否用更轻的模型或更低 effort 即可
- 追踪每周额度花销分布并找出最贵消息

## 场景标签

 · 领域:开发者/生产力工具

## 证据(README 行号)

> L5: A free browser extension for claude.ai that predicts how much of your 5-hour and weekly Claude limit a message will 
> L82: - **Topic recognition.** Classifies a message into 16 topic areas and sub-topics (Science · Physics, Engineering · 
> L99: - **An on-device task model.** Rules plus a small logistic-regression model (128 KB). Your corrections are learned 

## 星数曲线

```mermaid
xychart-beta
    title "H-ENES1/ai-assistant-claude 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `82552deffc0a` · [字段定义](../../DATASET.md)*
