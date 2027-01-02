# Kanvis-chen/kanvis-video

⭐ 68 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Kanvis-chen/kanvis-video) · [官网](https://kanvis-chen.github.io/kanvis-homepage/open/?tab=workbench) · 个人维护 · 中文 README

**把中文长文转成可导演可质检视频项目的 Codex Skill 与本地工作台**

Kanvis Video 以 Codex Skill 形式提供文章到视频的生产流水线：对中文长文做原文保真、口播改写、发音表、风险标记，再经语义分镜生成信息图、证据、流程、人物 PIP 等视觉结构，覆盖真人增强、无人出镜、数字分身三种模式，最后经分镜校验、媒体探测与人工视觉门禁发布。声音与数字人环节通过可替换适配器接入 HeyGen、ElevenLabs、MiniMax 或本地 CosyVoice，付费动作支持 off/confirm/auto 策略与成本上限。配套 Kanvis Studio 本地工作台提供画布、多轨时间轴与本地渲染，项目数据全部保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义分镜驱动的文章转视频流水线，支持三种出镜模式
- 声音/数字人供应商经适配器可替换，含本地 CosyVoice 路径
- 发布门禁：分辨率、FPS、音轨、授权状态与人工视觉审核检查
- 默认禁用隐式触发，付费生成需用户显式批准

## 适用场景

- 把公众号文章或课程稿批量转成有画面结构的视频
- 用本地无付费额度的方式先生成 Mock 项目检查流程
- 对医疗、法律、金融内容做事实核验后再发布视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L25: Kanvis Video 是 Kanvis System 中开源的视频制作能力层：用 Codex Skill 把长文、课程稿和知识库内容变成可导演、可检查、可发布的视频项目，再交给 Kanvis Studio 本地检查和编辑。
> L27: 当前内置的首个 workflow 是 `kanvis-article-to-video`：从原文保真、口播改写和语义分镜，到真人增强、无人出镜、数字分身、信息图、字幕、多语种配音路径、音频、渲染与发布门禁。
> L135: 这是一个 **Codex 编排 Skill**，不是托管服务，也不捆绑 HeyGen、MiniMax 或其他平台的 SDK、账号与额度。

## 星数曲线

```mermaid
xychart-beta
    title "Kanvis-chen/kanvis-video 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 54 --> 69
    line [55, 56, 57, 60, 61, 62, 64, 66, 67, 68, 68]
```

2026-12-04 55 → 2027-01-02 68（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7fc7254a6352` · [字段定义](../../DATASET.md)*
