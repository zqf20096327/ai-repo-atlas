# Reh1t/reel-pipeline

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Reh1t/reel-pipeline) · [官网](https://reh1t.github.io/reel-pipeline/) · 个人维护

**本地运行的产 品发布视频生成流水线：写稿、配音并动画化**

在用户自己的电脑上生成产品发布视频的流水线：读取产品页面、生成脚本，逐场景以图片预览，用户审批后合成配音、音乐与 3D 对象，并对结果执行 24 项检查（音量、节奏、静音等）。全程本地运行，不使用账号或 API 密钥；支持 Windows/Linux/Mac 与多种显卡方案，首次安装约下载 20 GB 模型与资源。代码 MIT 许可，视频渲染使用 Remotion（个人与 3 人以下公司免费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取产品页面自动生成脚本，逐场景预览后需人工 Approve 才合成视频
- 输出后执行 24 项自动检查（音量、节奏、静音等）
- 全程本地运行，$0 每条视频，无账号与 API 密钥
- 可搭配 coding agent 与 Blender 制作更复杂的 3D 镜头

## 适用场景

- 为自己的产品生成发布宣传短片
- 在审批分镜前逐行编辑脚本与屏幕文字
- 在无外部服务依赖的环境下生成带配音与 3D 的短视频

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13:  Made start to finish by reel-pipeline. It read the product page, wrote the story, voiced and
> L31: - **$0 per video.** Everything runs on your computer. No subscriptions, no accounts, no API keys.

## 星数曲线

```mermaid
xychart-beta
    title "Reh1t/reel-pipeline 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `384ca7b4462c` · [字段定义](../../DATASET.md)*
