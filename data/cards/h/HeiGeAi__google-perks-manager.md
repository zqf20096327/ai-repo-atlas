# HeiGeAi/google-perks-manager

⭐ 19 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/HeiGeAi/google-perks-manager) · [官网](https://www.heigeai.com/) · 个人维护 · 中文 README

**给 Google 订阅用户的本地权益核对与 Colab 算力桌面工作台**

本地运行的跨平台桌面应用，内置 46 项 Google 官方权益额度目录（Cloud 抵用金、Colab CU、Flow 积分、YouTube 会员等）与官方领取核验入口，按账号隔离管理多个 Google 账号的授权凭证与核验状态。可在 Colab 实例上一键部署 ComfyUI、MiniMax H3、Wan2.2、Breeze TTS 2 等应用并自动取回生成作品，作品可按项目归档至 Google Drive。提供 `GoogleManagerService --agent` 本地 CLI 供终端 Agent 读取状态，消耗算力的命令需显式 `--confirm`。仅提供安装包与源码构建，v0.10.7 起源码许可为 MITNC-1.0。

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

- 内置 46 项 Google 官方权益额度表与直达核验入口，本地按账号记录状态
- 多 Google 账号隔离管理，凭证仅保存在本机
- 在 Colab 实例（A100/H100/G4/L4/T4/TPU）一键部署 ComfyUI 与音视频生成应用
- 本地 `--agent` CLI 供终端 Agent 读取权益目录与账号状态

## 适用场景

- 逐项核对并领取 Google One / AI Pro / Ultra 套餐中容易漏领的权益
- 多 Google 账号的 Colab 算力余额与实例统一在一台电脑管理
- 用 Colab GPU 一键部署私有 ComfyUI 生成带音轨短视频
- 把权益与算力状态接入本机运行的终端 AI Agent

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L29: Google 订阅会员（Google One / Google AI Pro / Google AI Ultra）与开发者计划包含大量分散在不同域名的隐藏权益（Cloud 结算抵用金、Colab 算力单位、Flow 创作点数、No
> L34: |46 项官方权益核对|横向对比 Google AI Pro、Ultra 5x、Ultra 20x 与独立免费资格的官方额度、地区要求和试用限制，直达 Google 官方领取与核验页，并在本地按账号记录核验状态。|
> L36: |一键部署与音视频创作|在指定账号的 Colab 实例上一键部署私有 ComfyUI、MiniMax H3（带音轨视频）、Wan2.2 TI2V 5B、Breeze TTS 2 配音或 Qwen3 0.6B，生成后自动校验拉回本机

## 星数曲线

```mermaid
xychart-beta
    title "HeiGeAi/google-perks-manager 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 20
    line [8, 11, 13, 14, 15, 17, 18, 19, 19]
```

2026-12-10 8 → 2027-01-02 19（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c70226897cef` · [字段定义](../../DATASET.md)*
