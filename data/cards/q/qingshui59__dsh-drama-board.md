# qingshui59/dsh-drama-board

⭐ 3 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/qingshui59/dsh-drama-board) · [官网](https://qingshui59.github.io/dsh-drama-board/) · 个人维护 · 中文 README

**DeepSeek Harness 的 AI 短剧制作插件：梗概到竖屏成片**

以插件形式挂在 DeepSeek Harness 上的短剧工作台，流程覆盖立项、角色定妆照、分集、分镜出图、图生视频、配音与本机 ffmpeg 合成 9:16 MP4，发布页按抖音/B站/快手/视频号规则检查文案与封面。角色一致性靠程序把固定外貌逐字拼入提示词，火山方舟时另传定妆照参考图。不填 API Key 也能用本地草图、系统语音、运镜动效跑通全流程；也可脱离 Harness 以 Node.js 独立运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七步制作流水线：立项→角色→分集→分镜→出图→配音→成片
- 多引擎可选：出图/视频/配音/文本均可接火山方舟、智谱、硅基流动、可灵等并测试连通
- 不填 Key 可用本地草图、系统语音与运镜动效跑通全流程
- 发布页按平台规则检查标题、简介、话题与封面

## 适用场景

- 从一句话梗概批量产出竖屏短剧分镜与成片
- 管理短剧项目的角色定妆照、配音音色与素材库
- 发布前按抖音/B站/快手/视频号规则做合规检查

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: DeepSeek Harness 的 AI 短剧制作插件。从一句话梗概开始，依次完成角色定妆、分集、分镜出图、配音，最后在本机合成一条可以发布的 9:16 竖屏 MP4。
> L57: |写剧本|Harness 当前模型（默认，不用填 Key）；或自己的 DeepSeek / 智谱 / 硅基流动 / OpenAI 兼容接口|
> L91: 不装 Harness 也能用完整的工作台。Node.js 18 以上：

## 星数曲线

```mermaid
xychart-beta
    title "qingshui59/dsh-drama-board 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e22f9c892b12` · [字段定义](../../DATASET.md)*
