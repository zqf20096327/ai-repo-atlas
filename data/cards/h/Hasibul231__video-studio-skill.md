# Hasibul231/video-studio-skill

⭐ 4 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Hasibul231/video-studio-skill) · 个人维护

**供 Claude Code 使用的短视频制作技能：从脚本到成片**

一个安装到 Claude Code 的技能包，引导编码代理端到端制作 15 秒到数分钟的短视频（宣传、讲解、pitch、walkthrough）。核心机制：决策写入 project.json 等文件以抵抗会话压缩中断；先问需求、写故事与脚本，经 approve.js 哈希确认后才生成付费语音；画面用 HTML/GSAP 确定性时间线逐帧渲染；配备语速、响度（-16 LUFS）、黑帧、字幕速度等量化检查。非视频编辑器，不剪辑已有素材；多数路径仅在单台 macOS 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策与事实记录在文件中，会话清空后可精确续作
- 付费语音生成前有脚本与画面审批门（哈希锁定）
- HTML/GSAP 时间线逐帧渲染，每帧为时间的函数，渲染可复现
- 三条画面路线：HTML 动效、Remotion 2D 讲解、Google AI Studio+Flow 生成帧

## 适用场景

- 为产品做 45 秒竖版 TikTok/Reels 宣传视频
- 给管理层做带配音与字幕的 4 分钟 pitch 视频
- 录制真实产品界面做 walkthrough 并遮盖密钥字段

## 场景标签

`视频生成` `浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **video-studio** is a skill for Claude Code that guides a coding agent through making a polished short video end to 
> L11: - **Asks first, then tunes everything to the answers.** Topic, platform (YouTube, Shorts, Reels, TikTok, Facebook, 

## 星数曲线

```mermaid
xychart-beta
    title "Hasibul231/video-studio-skill 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `91513a53d9f1` · [字段定义](../../DATASET.md)*
