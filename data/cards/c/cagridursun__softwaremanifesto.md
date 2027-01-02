# cagridursun/softwaremanifesto

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cagridursun/softwaremanifesto) · [官网](https://softwaremanifesto.org) · 个人维护

**软件从业者关于 AI 与劳动的宣言网站（12 条原则，6 种语言）**

本仓库包含《软件劳动宣言》的文本、翻译与 Next.js 网站。宣言由设计、构建、测试和维护软件的从业者共同撰写，就 AI 改变工作时的决策提出 12 条原则并开放签名；土耳其语原文为权威版本，五语翻译带 sourceHash/contentHash 与 current/stale/inconsistent/missing 状态机，翻译非 current 时该语言签署关闭。站点本地 SQLite 存储，无外部服务（无分析、CAPTCHA、第三方表单），默认以合成数据本地预览运行，上线需按 runbook 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 条原则的宣言文本与 6 种语言版本，土耳其语原文为源并优先
- 版本不可变快照、内容哈希校验与公开变更历史（changelog）
- 编辑工具支持草案封存、翻译状态审批与再识别自动检查
- 签名/评论/建议等 API 端点，本地 SQLite，无外部服务调用

## 适用场景

- 阅读并签署关于 AI 时代软件劳动的宣言
- 在自己的语言环境下部署该宣言签名站点
- 参与对宣言文本的讨论、修改建议与版本演进

## 场景标签

 · 领域:开源信/社区文本

## 证据(README 行号)

> L5: People who design, build, test and maintain software ask for a say in the decisions that are made
> L6: while AI changes their work. This repository holds the text, its translations and the website.
> L22: “Yapay Zeka Çağında Yazılım Emeği Manifestosu”). Visitors read the 12 principles, comment on

## 星数曲线

```mermaid
xychart-beta
    title "cagridursun/softwaremanifesto 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4be4cb5ce596` · [字段定义](../../DATASET.md)*
