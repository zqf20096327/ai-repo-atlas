# shuanglongdujian/dsh-doubao-signin

⭐ 20 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shuanglongdujian/dsh-doubao-signin) · [官网](https://github.com/shuanglongdujian/dsh-doubao-signin) · 个人维护 · 中文 README

**DSH 的豆包账号插件：对话、识图、生图生视频与自动签到**

DeepSeek Harness 的插件，用用户自己的豆包账号接入对话、识图与创作能力：doubao-smart 按意图与积分水位自动路由档位，「豆包之眼」提供 8 种视觉理解模式，Seedream/Seedance 生成无水印图片与视频，并通过隐身无头浏览器完成每日签到与任务领取。内置 OpenAI/Anthropic/MCP 兼容网关供 Cherry Studio、Cursor、Claude Code、ComfyUI 等客户端接入。依赖豆包网页私有协议，无商业 SLA，仅限个人学习研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种模式的「豆包之眼」视觉理解与 24h SHA-256 本地缓存
- Seedream/Seedance 生成并优先换取无水印原图与 MP4 直链
- 免客户端隐身签到、多账号池管理与一键体检（Doctor）
- 本机 OpenAI/Anthropic/MCP 网关供多客户端接入

## 适用场景

- 在 DeepSeek Harness 里用豆包账号发起对话和识图
- 让 Cursor、Cherry Studio 等客户端通过本机网关调用豆包模型
- 自动完成豆包每日签到与任务额度领取
- 在 ComfyUI 中接入豆包生图生视频节点

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **在 DeepSeek Harness 里用豆包对话、识图和创作，也可以单独启动本机控制台。**
> L12: 在 DSH 的模型选择器里选 `doubao-smart` 就可以发起对话。也可以打开本机控制台，用「豆包之眼」提取截图里的文字，或生成图片和视频。设置页里的额度看板能查看账号余量，遇到问题可以先跑「体检」。
> L96: |**`doubao-smart` 智能省流 + 15 云端模型 + 稳定性防护**|按提问意图、上下文长度（>40K 自动切 300K 长窗）与剩余积分水位自动权衡 `0x` 免费 / `0.01x` 超省流 / `0.46x`

## 星数曲线

```mermaid
xychart-beta
    title "shuanglongdujian/dsh-doubao-signin 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 6 --> 21
    line [7, 12, 13, 14, 15, 16, 17, 18, 20, 20]
```

2026-12-10 7 → 2026-12-25 20（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `975ec2544a5e` · [字段定义](../../DATASET.md)*
