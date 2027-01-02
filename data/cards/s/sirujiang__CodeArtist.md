# sirujiang/CodeArtist

⭐ 74 · Python · 推送 2026-12-28 · [GitHub](https://github.com/sirujiang/CodeArtist) · [官网](https://sirujiang.github.io/CodeArtist/) · 组织维护 · 中文 README

**把绘画风格编译为可复用 Python 代码的绘图引擎，供 AI agent 调用**

CodeArtist 将绘画风格编码为可复用的 Python 渲染代码，场景定义运动与构图，渲染器负责配色、笔触与纹理；渲染时无需读取参考画作。提供 24 种内置风格，通过 agent skill（codeartist、codeartist-style-lab 等）在编码 agent 中以自然语言提示驱动绘图、重绘与新建风格；研究分支增加 200 shapes、8 风格与文字绘图/素材重绘/风格创建三项技能。渲染本地运行、无需 API key，仅支持 Python 3.10+ 源码安装。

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

- 把绘画风格转为可复用 Python 代码，渲染时不读参考画作
- 提供 agent skills：文字绘图、参考图重绘、从画作创建新风格
- 24 种内置风格与研究分支 8 风格、200 shapes
- 本地渲染，无需 API key，支持生成动画（video 扩展）

## 适用场景

- 让编码 agent 用指定画风生成插画或动画
- 把自己的画作提炼成可复用的画风代码
- 科研插图按统一风格批量绘制（细胞、卫星、DNA 等）

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L9: CodeArtist turns a painting style into reusable Python code. The scene defines **what moves and where**. The rendere
> L13: - **2026-12-28** · CodeArtist Research adds 200 shapes, 8 styles and 3 agent skills for drawing from text, redrawin
> L55: python -m pip install -e "./engine[video]"

## 星数曲线

```mermaid
xychart-beta
    title "sirujiang/CodeArtist 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 81
    line [4, 5, 7, 11, 12, 58, 69, 74, 74]
```

2026-12-18 4 → 2027-01-02 74（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `67be4bccd869` · [字段定义](../../DATASET.md)*
