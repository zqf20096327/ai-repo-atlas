# shuanglongdujian/dsh-doubao-signin

⭐ 20 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shuanglongdujian/dsh-doubao-signin) · [官网](https://github.com/shuanglongdujian/dsh-doubao-signin) · 个人维护 · 中文 README

**让 DeepSeek Harness 用户接入豆包账号的对话/识图/生图/签到插件**

DeepSeek Harness 的插件，使用用户自己的豆包账号在本机完成：doubao-smart 按意图与额度自动路由对话、8 种模式的图片理解、Seedream 生图与 Seedance 生视频、隐身浏览器自动签到与多账号池管理，并提供 OpenAI/Anthropic/MCP 协议的本机网关供 Cherry Studio、Cursor、Claude Code、ComfyUI 等客户端接入。凭据保存在本机，未配置的可选扩展默认隐藏。上游基于豆包私有协议，无商业 SLA，README 声明仅限个人学习研究使用。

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

- doubao-smart 按意图、上下文长度与积分水位自动路由 0x/0.01x/0.46x 档位
- 「豆包之眼」8 种视觉理解模式与 24h SHA-256 本地缓存
- 免客户端隐身签到、多账号池管理与一键体检（Doctor）
- 本机 OpenAI/Anthropic/Vision/MCP 网关与 ComfyUI 节点包

## 适用场景

- 在 DSH 对话里让文本模型直接看图、提取表格 JSON
- 用自己的豆包账号生成图片和视频并自动去水印
- 免打开客户端自动完成每日签到与里程碑任务领取
- 把豆包模型以 OpenAI/Anthropic 协议接入 Cursor、Claude Code 等客户端

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **在 DeepSeek Harness 里用豆包对话、识图和创作，也可以单独启动本机控制台。**
> L90: |**`doubao-smart` 智能省流 + 15 云端模型 + 稳定性防护**|按提问意图、上下文长度（>40K 自动切 300K 长窗）与剩余积分水位自动权衡 `0x` 免费 / `0.01x` 超省流 / `0.46x`
> L91: |**「豆包之眼」免费视觉理解（8 种模式）**|让纯文本 DeepSeek 模型零成本看图：支持 `general`（通用）、`ocr`（文字表格）、`ui`（界面审查）、`debug`（报错诊断）、`diff`（多图对比）、`

## 星数曲线

```mermaid
xychart-beta
    title "shuanglongdujian/dsh-doubao-signin 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 6 --> 21
    line [7, 12, 13, 14, 15, 16, 17, 18, 20, 20]
```

2026-12-10 7 → 2026-12-24 20（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0fc18c46aacb` · [字段定义](../../DATASET.md)*
