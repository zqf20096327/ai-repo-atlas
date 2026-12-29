# krishnasharma2212/stream-clip-machine

⭐ 17 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/krishnasharma2212/stream-clip-machine) · [官网](https://krishnasharma.online) · 个人维护 · 中文 README

**24/7 监播 GTA 6 直播、自动剪辑竖屏短片并发布的流水线**

在一台 Windows 笔记本上持续运行：发现 Twitch/YouTube Live 上的热门 GTA 6 直播，滚动录制画面与聊天，通过聊天热度与"how/where"提问信号检测精彩时刻，交给 Claude Code 会话进行筛选与剪辑（加字幕、解说卡），每日最多发布 5 条到 YouTube Shorts，可选经 AutoDM 服务器发布 Instagram。带看门狗自检、A/B 风格测试、配置文件调参与清理策略。依赖付费 Claude 计划与 Chrome 扩展上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天信号检测：聊天激增 + how/where 提问双通道触发剪辑
- Claude Code 会话执行 triage、剪辑与上传修复，决策存于 edit.json
- 看门狗每 20 分钟自检，必要时调用 Sonnet 会话修复（每日限 3 次）
- discovery.block 屏蔽不允许剪辑的主播并为每条视频署名

## 适用场景

- 自动把直播精彩瞬间剪成带解说与字幕的竖屏短片
- 每日定时发布到 YouTube Shorts 与 Instagram Reels
- 改配置追踪 GTA 6 以外的其他游戏直播

## 场景标签

`浏览器自动化` `语音识别` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: One Windows laptop, running 24/7. It watches the biggest live GTA 6 streams, notices the moment chat asks "how did h
> L75: - Claude Code with a paid Claude plan (triage + editing run as Claude Code sessions).

## 星数曲线

```mermaid
xychart-beta
    title "krishnasharma2212/stream-clip-machine 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-15", "2026-12-18", "2026-12-29"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-30 14 → 2026-12-29 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d3fcdf360788` · [字段定义](../../DATASET.md)*
