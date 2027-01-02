# zubair13411/SPACESAGE

⭐ 6 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/zubair13411/SPACESAGE) · [官网](https://spacesage.netlify.app/) · 组织维护

**把 NASA 地球影像转换为可播放旋律的网页音乐工具**

SPACESAGE 读取 NASA Earth Information Center 图片，将图片从左到右切成 48 个时间片，每片分三个波段测量暖色度、亮度与对比度，分别映射为主旋律、低音与高频声层，按各主题的音阶、乐器与节奏合成旋律；支持六种气候主题或自上传图片，提供连续播放、波形视图、WAV 导出、浏览器语音朗读与 Android 震动反馈。网页端与 Python 端实现同一分析算法。为 NASA Space Apps Challenge 2026 而建，面向普通公众。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片按 48 时间片×3 波段提取暖度/亮度/对比度并映射为旋律
- 支持六种气候主题与自定义图片，可导出 WAV 文件
- 25ms lookahead 调度器防止播放漂移
- 网页（js/analysis.js）与 Python（analyze.py）分析结果一致性达 10⁻¹³

## 适用场景

- 把 NASA 气候影像转换成旋律来聆听地球变化
- 为无法阅读图表的人提供听觉形式的数据呈现
- 选择气候主题连续播放并带字幕讲解

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L26: 2. Each slice is split into **three bands** (top, middle, bottom). Warmth (red minus blue) and brightness are measu
> L27: 3. The **middle band** sets the lead melody (warmer = higher). The **bottom band** sets a deep bass and the **top b

## 星数曲线

```mermaid
xychart-beta
    title "zubair13411/SPACESAGE 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8c15d58247c3` · [字段定义](../../DATASET.md)*
