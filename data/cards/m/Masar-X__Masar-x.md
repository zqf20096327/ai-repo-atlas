# Masar-X/Masar-x

⭐ 21 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Masar-X/Masar-x) · [官网](https://masarx.vercel.app) · 组织维护

**面向大学生的双语 AI 学习平台：资料、测验与 AI 导师**

基于 Next.js 16 + Supabase 的单仓库多端学习平台，为大学生提供学习摘要、互动课程、测验与成绩跟踪，AI 辅助通过服务端边界提供、供应商密钥不下发客户端。Web 已上线，Electron 桌面端已发布安装包并内置自动更新，Expo 移动端在开发中。英语/阿拉伯语双语设计并支持 RTL。代码 AGPL-3.0 许可，教育内容与品牌不在授予范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web/桌面/移动三端共享一个 Supabase 后端与 shared 包
- 服务端判分的测验系统，分数不可由客户端伪造
- AI 请求经加固的服务端边界，供应商密钥留在服务端
- 英语/阿拉伯语完整本地化并支持 RTL

## 适用场景

- 大学生查阅课程摘要、参加测验并跟踪成绩
- 使用 AI 助手获取学习辅导
- 按周课表安排 1-4 学年的学习计划

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: Study summaries, interactive courses, quizzes, AI-powered assistance, and complete learning management — bilingual (
> L24: - **AI-powered assistance** — study help served through a hardened server-side boundary (provider keys never reach 
> L26: - **Cross-platform** — one Supabase backend and one shared package powering web, desktop, and mobile apps.

## 星数曲线

```mermaid
xychart-beta
    title "Masar-X/Masar-x 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-20"]
    y-axis "stars" 11 --> 22
    line [12, 14, 15, 18, 21, 21]
```

2026-11-21 12 → 2026-12-20 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `abaeda5e56b4` · [字段定义](../../DATASET.md)*
