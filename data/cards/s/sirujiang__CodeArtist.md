# sirujiang/CodeArtist

⭐ 74 · Python · 推送 2026-12-28 · [GitHub](https://github.com/sirujiang/CodeArtist) · [官网](https://sirujiang.github.io/CodeArtist/) · 组织维护

**将绘画风格转为可复用 Python 代码的绘制引擎，供 AI agent 生成插画与动画**

CodeArtist 把绘画风格编码为可复用的 Python 渲染代码：场景定义内容与运动，渲染器负责颜色、笔触与纹理；不同 coding agent 可使用同一风格，运行时无需访问原画。内置 24 种风格（starry_night、the_scream 等），提供 codeartist 与 codeartist-style-lab 两个技能入口，后者可从用户提供的画作提取新风格。支持本地 Python 3.10+ 渲染静态图与视频，无需 API key。随附 arXiv 论文与多组动画示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 种内置风格，渲染器不读取参考画
- codeartist-style-lab 可从用户画作提取可复用新风格
- 本地渲染无需 API key，支持插画与视频输出
- 输出可编辑的 Python 场景源码

## 适用场景

- 让 coding agent 用多种艺术风格绘制同一场景并输出对比图
- 把自己的画作风格固化成可复用的代码风格
- 以可编辑 Python 源码形式保存并二次修改生成的作品

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L9: CodeArtist turns a painting style into reusable Python code. The scene defines **what moves and where**. The rendere
> L50: python -m pip install -e "./engine[video]"
> L64: Same harbor, 24 ways to paint it. Copy a style ID into your prompt or pass it to `--style`. Reference paintings are

## 星数曲线

```mermaid
xychart-beta
    title "sirujiang/CodeArtist 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 81
    line [4, 5, 7, 11, 12, 58, 69, 74]
```

2026-12-18 4 → 2027-01-01 74（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `10e931cd7e04` · [字段定义](../../DATASET.md)*
