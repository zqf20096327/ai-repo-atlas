# shuanglongdujian/dsh-doubao-signin

⭐ 21 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shuanglongdujian/dsh-doubao-signin) · [官网](https://github.com/shuanglongdujian/dsh-doubao-signin) · 个人维护 · 中文 README

**给 DeepSeek Harness 接入豆包对话/识图/生图与签到的插件**

DeepSeek Harness 的插件，也支持独立启动本机控制台：通过用户自己的豆包账号接入对话（doubao-smart 智能路由）、8 模式视觉识图、Seedream/Seedance 生图生视频、隐身签到与多账号池管理，并提供 OpenAI/Anthropic/Vision/MCP 兼容网关供 Cherry Studio、Cursor、Claude Code、ComfyUI 等客户端接入。依赖 Node.js ≥22.19.0 与 Chrome/Edge 扫码登录，凭据保存在本机。README 明确上游为私有协议、无商业 SLA，仅限个人学习研究使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- doubao-smart 按意图/上下文长度/剩余额度自动路由 0x/0.01x/0.46x 档位
- 「豆包之眼」8 种视觉模式（OCR/UI/debug/diff 等）带 SHA-256 本地缓存
- Seedream 生图与 Seedance 无水印生视频，多引擎 A/B/C 对比
- 免客户端隐身签到、多账号池与一键体检（Doctor）

## 适用场景

- 在 DeepSeek Harness 里用豆包账号发起对话和识图
- 让 Cursor/Claude Code 等客户端通过本机网关调用豆包模型
- 自动完成多账号每日签到与额度管理
- 在 ComfyUI 中接入豆包云端生图生视频节点

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **在 DeepSeek Harness 里用豆包对话、识图和创作，也可以单独启动本机控制台。**
> L12: 在 DSH 的模型选择器里选 `doubao-smart` 就可以发起对话。也可以打开本机控制台，用「豆包之眼」提取截图里的文字，或生成图片和视频。设置页里的额度看板能查看账号余量，遇到问题可以先跑「体检」。
> L110: |**OpenAI / Anthropic / Vision / MCP 网关**|在设置页开启 `openaiGatewayEnabled` 或独立跑 `npm run gateway` / `npm run mcp`；支持 

## 星数曲线

```mermaid
xychart-beta
    title "shuanglongdujian/dsh-doubao-signin 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 22
    line [7, 12, 13, 14, 15, 16, 17, 18, 20, 21, 21]
```

2026-12-10 7 → 2027-01-01 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `17c9d8aab441` · [字段定义](../../DATASET.md)*
