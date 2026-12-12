# hemiao-ai/hemiao-geography-community

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/hemiao-ai/hemiao-geography-community) · [官网](https://geography.hemiaoji.com/) · 组织维护 · 中文 README

**K12 地理学习工作台：互动探究、地图练习与 AI 问答，可自托管**

可自行部署、免登录的地理探究工作台，基于 Next.js/React/TypeScript/Tailwind 构建。提供 33 节互动探究（地球运动、等高线等）、4 册人教版初中课程路线与 68 册参考教材入口、经纬度定位单机竞技场、章节进度记录（存于浏览器本地）。接入兼容 OpenAI Chat Completions 的模型服务后开启「AI 地理向导」问答与出题；19 节探究需配置天地图 Key 后使用底图。学习记录不依赖账号或数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 节互动探究与 4 册人教版初中课程路线
- 经纬度定位竞技场，按用时与连击计分
- 接入 OpenAI 兼容接口的 AI 地理向导，支持问答与出题
- 免登录自托管，学习记录保存在浏览器本地

## 适用场景

- 给学生自托管一个免登录的地理互动学习站
- 课堂上用地球仪与等高线沙盘做探究式教学
- 练习经纬度定位并记录个人最高分
- 接入自有模型后让学生向 AI 问地理概念或生成练习题

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个可以自行部署、免登录的地理探究工作台。学生可以转动地球仪观察昼夜，用等高线沙盘读地形，再去竞技场练习经纬度定位。
> L27: |AI 地理向导|接入自有模型后，可以免登录问地理概念、追问现象原因或请向导出题。课件中的「问 AI」会带上当前小节。|
> L73: |`GEOGRAPHY_AI_BASE_URL`|兼容 OpenAI Chat Completions 接口的服务基地址，例如 `https://api.openai.com/v1`。应用会拼接 `/chat/completion

## 星数曲线

```mermaid
xychart-beta
    title "hemiao-ai/hemiao-geography-community 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b0c879542fce` · [字段定义](../../DATASET.md)*
