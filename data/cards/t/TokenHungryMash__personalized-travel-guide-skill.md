# TokenHungryMash/personalized-travel-guide-skill

⭐ 84 · HTML · MIT · 推送 2026-11-13 · [GitHub](https://github.com/TokenHungryMash/personalized-travel-guide-skill) · 个人维护 · 中文 README

**Codex Agent 技能：生成可离线打开的个性化旅行手册网页**

以 Agent Skill 形式发布的旅行手册生成工具：在 Codex 中调用后生成单文件 HTML，内容覆盖目的地介绍、逐日行程、地点库、餐饮购物指南、语言锦囊、行前清单与分摊记账。产物内嵌照片、字体与地图，无需服务即可离线打开，适配桌面与手机阅读；个人笔记与账目存于浏览器本地。生成过程需联网检索及文件、图片、浏览器操作能力，且宿主环境需 Python 3.10+。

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

- 生成单文件离线 HTML 手册，照片/字体/地图内嵌
- 逐日行程含备选方案、转场方式与营业限制条件
- 内置分摊记账工具，支持多成员、多币种统计
- 旅行模式针对手机优化：紧凑时间轴与当天提醒折叠

## 适用场景

- 行前生成某城市的完整攻略手册并离线携带
- 旅途中用手机查看当天行程、备选与语言锦囊
- 与同伴旅行时记录账目并自动分摊费用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: 旅行杂志 4.0 将目的地介绍、每日行程和旅途工具放进一份可离线打开的 HTML。行前用来认识城市、比较餐厅和安排路线；旅途中切换旅行模式，查当天行程、找备选、记笔记和分摊费用。
> L61: 3. 在 Codex 中说：`使用 $build-personalized-travel-guide-open-source 开始制作旅行手册。`
> L66: 需要 Python 3.10+ 及工作台 requirements.txt 中的依赖；浏览器验收需要 Node.js、Chromium 和相应依赖。生成过程需要联网检索及文件、图片和浏览器操作能力；生成的单文件可离线阅读。4.0 

## 星数曲线

```mermaid
xychart-beta
    title "TokenHungryMash/personalized-travel-guide-skill 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 84]
```

2026-11-10 81 → 2026-12-09 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `414fcf424ea2` · [字段定义](../../DATASET.md)*
