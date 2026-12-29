# geeknik/ai-tab-grouper

⭐ 16 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/geeknik/ai-tab-grouper) · [官网](https://deepforkcyber.com/) · 个人维护

**本地分析网页文本、自动整理浏览器标签页的扩展**

面向 Brave 浏览器的标签页分组扩展：读取标签页内容，用 TF-IDF、BM25、关键词提取、LSA 及 QCO 等算法计算相似度并自动归组，支持调节相似度阈值、分组间隔、BM25/LSA 参数，忽略固定标签页并跨会话保留分组。所有分析在浏览器本地完成，README 声明不收集或传输个人数据。安装方式为下载源码后在开发者模式加载未打包扩展；Firefox 支持列于未来计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种文本分析算法加 QCO 可选，参数可调
- 全部处理在浏览器本地执行，声明不收集/传输数据
- 忽略固定标签页，支持定时与手动分组
- 提供多种预设配置方案（研究/工作/新闻等）

## 适用场景

- 研究时把相关主题的资料页自动归到一组
- 多项目并行工作时分项目整理标签页
- 对比购物商品页按属性归组

## 场景标签

 · 领域:浏览器/效率工具

## 证据(README 行号)

> L3: AI Tab Grouper is a Brave extension that automatically organizes your tabs into groups using AI-powered text analysi
> L9: - Automatically groups related tabs using advanced text analysis
> L20: - Respects user privacy by performing all processing locally
> L157: This extension does not collect or transmit any personal data. All text analysis and grouping operations are **per

## 星数曲线

```mermaid
xychart-beta
    title "geeknik/ai-tab-grouper 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `68ab7e3088a2` · [字段定义](../../DATASET.md)*
