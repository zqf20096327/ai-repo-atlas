# AOSSIE-Org/Social-Street-Smart

⭐ 55 · Jupyter Notebook · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/AOSSIE-Org/Social-Street-Smart) · [官网](https://chromewebstore.google.com/detail/social-street-smart/ddjcjpfkmcgpgpjhlmdenmionhbnpagm?hl=ml) · 组织维护

**检测标题党/仇恨言论/假新闻的 Chrome 扩展**

以 React+TypeScript 编写的 Chrome 扩展，搭配多个 Python 后端 API：对网页内容运行标题党、仇恨言论、假新闻与图像虚假信息检测，并追踪浏览行为与检查网站信誉。模型文件与数据集不随仓库分发，需从 Kaggle/Stanford NLP 手动下载放入指定目录；后端经 docker compose 一键启动多个检测服务，扩展以开发者模式加载 dist 目录运行。许可为 CC-By-NC-ND 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标题党/仇恨言论/假新闻/图像虚假信息四类检测 API
- 网站信誉检查与浏览行为追踪
- docker compose 启动全部后端检测服务
- 预训练 ML 模型（TensorFlow）

## 适用场景

- 浏览新闻时提示疑似标题党与假新闻内容
- 过滤评论区仇恨言论与辱骂语言
- 识别图片中的虚假信息

## 场景标签

 · 领域:浏览器扩展/内容安全

## 证据(README 行号)

> L9: - **ML Models**: Pre-trained models for clickbait, hate speech, and fake news detection
> L13: - Clickbait detection

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/Social-Street-Smart 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-27 54 → 2026-12-26 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f13dee85e96a` · [字段定义](../../DATASET.md)*
