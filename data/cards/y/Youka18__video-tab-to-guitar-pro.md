# Youka18/video-tab-to-guitar-pro

⭐ 6 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Youka18/video-tab-to-guitar-pro) · 个人维护 · 中文 README

**面向吉他手的 AI Agent 技能：视频 TAB 谱转 Guitar Pro 8 文件**

一个遵循 SKILL.md 标准的 Agent 技能包，由 AI Agent 调用本地工具（yt-dlp、FFmpeg、Python 脚本、视觉模型）完成：下载 YouTube/B站/本地视频、抽帧识别画面中的 TAB 谱、生成 .gp5 谱面（保留推弦/揉弦/滑音等记号）、基于音频瞬态测算 BPM，并将原曲 MP3 与毫秒级 SyncPoints 内嵌进 Guitar Pro 8 的 .gp 文件。限制：仅适用于画面中出现谱面的视频，纯音频扒谱不在覆盖范围；最终 .gp 转换需用户本机安装 Guitar Pro 8 并手动保存一次。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持静态翻页谱、半透明动态叠谱、连续横向滚动谱三类画面谱
- 音频瞬态测算真实 BPM 与逐小节重拍落点，写入毫秒级 SyncPoints
- 生成谱面保留推弦幅值、揉弦、三连音、滑音、击勾弦、鬼音等记号
- SKILL.md 标准格式，兼容多种支持本地工具调用的 Agent

## 适用场景

- 把 YouTube/B站带画面 TAB 谱的教学视频做成可降速循环的 .gp 练琴文件
- 免去手动录入谱面和逐个拖同步点的流程
- 给吉他教学素材批量生成带原声音频的乐谱工程

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: > **一句话介绍**：给 AI Agent 发一条带画面 TAB 谱的 YouTube / B站 / 本地视频链接，自动把视频里的 TAB 谱做成原生 **Guitar Pro 8（`.gp`）** 文件，并且把**原曲音频内嵌进
> L21: 3. **逐小节核对五线谱与 TAB 指法**，生成原生 `.gp5` 谱（保留推弦幅值、揉弦、三连音、滑音、击勾弦、倚音、鬼音与和弦标记，自动校验每小节时值满拍）。
> L38: 本 Skill 采用开放的 `SKILL.md` 标准，**一次下载，各大支持本地工具调用的 AI Agent 全部通用**：

## 星数曲线

```mermaid
xychart-beta
    title "Youka18/video-tab-to-guitar-pro 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-31 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `078eb81e5969` · [字段定义](../../DATASET.md)*
