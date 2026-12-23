# hyeok-yoo/ha-gemini-decision

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/hyeok-yoo/ha-gemini-decision) · 个人维护

**智能家居用户：把 Gemini Decision 接入 HA，问是/否得到概率**

面向 Home Assistant 的社区自定义集成，将 Gemini Decision 模型注册为原生 ai_task.evaluate 实体，为自动化中的是/否、多选与打分问题返回 0-1 概率、选项或分数，替代解析聊天模型的自由文本。支持附加摄像头快照、音频、视频和文档作为多模态输入，也可仅用传感器状态文本。通过纯 HTTP 调用 Gemini API，无 Python 依赖，可复用内置 Google Generative AI 集成的 API key，对格式异常的返回做严格校验并重试瞬态错误。要求 Home Assistant 2026.11 及以上版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种题型：是/否概率、多选项概率分布、自定义量表打分
- 多模态输入：摄像头快照、音频、视频、PDF/CSV 等文档
- 纯 HTTP 调用 Gemini API，零 Python 依赖
- 答案严格校验，瞬态 API 错误自动重试两次

## 适用场景

- 门铃触发后判断门口是否有人并按阈值执行自动化
- 用概率判断房间里的人在哪个区域
- 对厨房等场景的整洁程度做 0-3 打分并驱动提醒

## 场景标签

 · 领域:智能家居/自动化

## 证据(README 行号)

> L48: - **Native Home Assistant entity**: plugs into the Decisions slot that Home Assistant added in 2026.11. No custom a
> L117: The entity sends your `state` text, attachments and questions to the Gemini Decisions API in one request, checks t

## 星数曲线

```mermaid
xychart-beta
    title "hyeok-yoo/ha-gemini-decision 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `80b0ebeb6a7d` · [字段定义](../../DATASET.md)*
