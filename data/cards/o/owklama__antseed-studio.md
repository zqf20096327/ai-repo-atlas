# owklama/antseed-studio

⭐ 7 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/owklama/antseed-studio) · 个人维护

**浏览器内 AI 图像视频生成与剪辑工作室，按秒向卖家付费**

运行在 Antseed 点对点网络上的 AI 图像与视频工作室：连接钱包后在浏览器内生成图像和视频，逐卖家以 Base 链上的 USDC 直接付款，无账号、无订阅、无中间服务器。剪辑室按时间轴片段操作视频，提供提示词、重光照、换场景、换人、升分辨率等 8 种编辑工具。含本地 MCP 服务器，供机器上的 agent 列出模型与价格、生成和剪辑视频，并设有每日/每任务 USDC 消费上限。项目处于早期阶段，导出合并文件功能未实现，文件仅存于浏览器本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内生成图像与视频，以 USDC on Base 向卖家直接按次付费
- 时间轴片段级视频编辑：relight、swap person、change location、upscale 等 8 种工具
- 内置本地 MCP 服务器，agent 可生成/剪辑视频并有独立密钥与消费限额
- 文件存储于浏览器 IndexedDB，可选保存到本地文件夹

## 适用场景

- 在浏览器里生成 AI 图像和视频并按秒付费给点对点网络卖家
- 对视频的指定片段做 AI 编辑（换场景、换人、重光照等）
- 让本地 MCP agent 代为生成和剪辑视频并自动结算费用

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Antseed Studio** is an AI image and video studio that runs on the Antseed peer-to-peer
> L14: network. Connect a wallet and generate in the browser, paying each seller directly in USDC on
> L116: client) can list models and prices, make images and video, edit a video, and finish it:

## 星数曲线

```mermaid
xychart-beta
    title "owklama/antseed-studio 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-31 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4714ef78dd6c` · [字段定义](../../DATASET.md)*
