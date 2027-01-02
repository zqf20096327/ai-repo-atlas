# Nikhil210206/FitYou

⭐ 18 · HTML · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Nikhil210206/FitYou) · [官网](https://fit-you-six.vercel.app/) · 个人维护

**开源健身伴侣 Web 应用：生成训练与印度菜饮食计划并带 AI 教练**

基于 Flask 的单应用健身网站，无需前端构建步骤。根据身高体重计算 BMI 生成热身-训练-放松训练例（180+ 动作库），按 Mifflin-St Jeor 公式估算 BMR/TDEE 生成 1–30 天、每日六餐的印度菜饮食计划，并针对糖尿病、高血压等疾病提供饮食指引。AI 部分为 Gemini 2.5 Flash 驱动的 FitAI Coach 聊天助手（限健身/营养/恢复话题，带语音输入与模型自动回退），训练与教练功能需注册账号。提供 Vercel/Render 部署配置，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 BMI 与 180+ 动作库生成三段式训练例
- Mifflin-St Jeor 公式计算 TDEE 生成 1–30 天印度菜多餐计划
- Gemini 2.5 Flash 驱动的健身聊天教练，带模型回退与语音输入
- 针对四种慢性疾病添加饮食指引

## 适用场景

- 根据体重目标自动生成多日饮食计划
- 按自身体测数据获取分级训练安排
- 向 AI 教练询问健身与营养问题
- 查找按专长与城市分类的教练目录

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: Most fitness apps are paywalled, generic, or built around Western diets. FitYou is a free, open-source alternative 
> L40: |🤖|**FitAI Coach**|A chat assistant powered by Gemini 2.5 Flash, scoped to fitness, nutrition and recovery, with vo
> L63: |AI|Google Gemini via `google-generativeai` (`gemini-2.5-flash` by default)|

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil210206/FitYou 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-12-04 19 → 2027-01-02 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `22ac5c3d8ff7` · [字段定义](../../DATASET.md)*
