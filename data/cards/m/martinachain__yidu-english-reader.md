# martinachain/yidu-english-reader

⭐ 37 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/martinachain/yidu-english-reader) · 个人维护 · 中文 README

**面向中文学习者的英文阅读器：AI 查词拆句加 SRS 复习**

面向中文学习者，提供网页阅读器与浏览器插件两个入口：导入 EPUB/PDF/Markdown，双击查词、划选拆句，AI 生成释义、句子结构解析与翻译；查过的词句自动沉淀进生词本与句子库，并按间隔重复排期复习。纯前端架构，数据存浏览器 IndexedDB，无账号与后端；AI 查词拆句需用户自填 DeepSeek API Key，浏览器直连官方接口。数据不跨设备同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双击查词与划选拆句，AI 结合上下文生成释义与句子解析
- 生词本、句子库与 SRS 复习队列在阅读器和插件间共享
- 纯前端部署，数据全部存本地浏览器 IndexedDB
- 浏览器插件支持任意英文网页划词划句，离线词典查词无需联网

## 适用场景

- 读英文原版电子书时随查随记生词
- 刷英文新闻网页时划句解析并加入复习计划
- 按间隔重复日程复习查过的生词和句子

## 场景标签

 · 领域:语言学习/教育工具

## 证据(README 行号)

> L9: **易读**是一个面向中文学习者的英文阅读工具，一个产品、两个入口：
> L11: - 📖 **网页阅读器** —— 导入 EPUB / PDF / Markdown，双击查词、划选拆句
> L105: - **AI**：浏览器用 `fetch` 直连 DeepSeek 官方接口（`deepseek-chat` 模型），无服务端代理

## 星数曲线

```mermaid
xychart-beta
    title "martinachain/yidu-english-reader 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-12-04 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a510eb6f3381` · [字段定义](../../DATASET.md)*
