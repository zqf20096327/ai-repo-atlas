# HeiGeAi/google-perks-manager

⭐ 18 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/HeiGeAi/google-perks-manager) · [官网](https://www.heigeai.com/) · 个人维护 · 中文 README

**多账号 Google AI 订阅权益与 Colab 算力的本地桌面管理工具**

本地运行的跨平台桌面应用（macOS Apple 芯片 / Windows x64），面向订阅 Google One（AI Pro/Ultra）、学生优惠或 Google Developer Program 的用户，集中核对 40 项官方权益额度与领取入口。支持多账号 OAuth/官方 Colab CLI 授权隔离存储，按账号查看 Colab 算力余额与实例，一键在 A100/H100 等 GPU 上部署 ComfyUI、MiniMax H3、Wan2.2、Breeze TTS 2 并自动取回生成文件；提供本地 --agent CLI 供终端 Agent 调用，消耗算力的命令需 --confirm 显式确认。凭证与作品仅存本机，无中心化服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 40 项 Google 官方权益额度表与直达核验入口，按账号本地记录核验状态
- 多账号隔离授权（官方 google-colab-cli / 桌面 OAuth），凭证仅存本地
- 一键在 Colab GPU（T4/L4/A100/H100/G4）部署 ComfyUI、MiniMax H3、Wan2.2、Breeze TTS 2、Qwen3 0.6B 并自动校验取回作品
- 内置 --agent 本地 CLI 供 Claude Code 等终端 Agent 读取权益目录与账号状态

## 适用场景

- 多 Google 账号的订阅权益逐项核对与领取状态记录
- 用 Colab GPU 算力一键部署私有 ComfyUI 生成 AI 短片与配音
- 避免浏览器多账号切换导致的额度漏领与串号
- 把生成的作品按项目目录归档到 Google Drive 同步文件夹

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: **谷歌羊毛管理器（Google Perks Manager）** 是由 HeiGeAi 开源的本地跨平台桌面应用（支持 macOS Apple 芯片与 Windows x64，MIT 许可证，当前版本 v0.10.3）。
> L29: Google 订阅会员（Google One / Google AI Pro / Google AI Ultra）与开发者计划包含大量分散在不同域名的隐藏权益（Cloud 结算抵用金、Colab 算力单位、Flow 创作点数、No
> L36: |一键部署与音视频创作|在指定账号的 Colab 实例上一键部署私有 ComfyUI、MiniMax H3（带音轨视频）、Wan2.2 TI2V 5B、Breeze TTS 2 配音或 Qwen3 0.6B，生成后自动校验拉回本机

## 星数曲线

```mermaid
xychart-beta
    title "HeiGeAi/google-perks-manager 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 7 --> 19
    line [8, 11, 13, 14, 15, 17, 18, 18]
```

2026-12-10 8 → 2026-12-23 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `948bedce8a43` · [字段定义](../../DATASET.md)*
