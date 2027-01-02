# sarthakrawool/shuttrr

⭐ 5 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sarthakrawool/shuttrr) · 个人维护

**让 Mac 在低内存下运行大型视频/图像模型并生成视频**

Mac 原生引擎与应用，通过分阶段释放、从 SSD 流式读取 transformer 权重等低内存步骤运行 LongCat-Video-Avatar、Wan 2.1 等视频扩散模型，作者声称输出与全内存运行逐位一致。提供 macOS 应用（无需 Terminal）、CLI、本地 HTTP API、OpenAI 兼容 images 端点、MCP 工具与 ComfyUI 节点。仅支持 Apple silicon 与 macOS 14+，一次只运行一个请求， refuses 无法运行的模型类型并说明原因。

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

- 分块从 SSD 流式读取权重，LongCat 峰值内存约 14 GB，作者声称输出逐位一致
- 内存看门狗：swap 增长时清理缓存或停止请求以保护系统
- 提供本地 HTTP API、OpenAI 兼容 images 端点、MCP 工具与 ComfyUI 节点
- 模型清单按本机内存分为 Recommended / Fits but barely / Doesn't fit 三档

## 适用场景

- 在 16-24 GB 内存的 Mac 上生成文生视频与数字人说话视频
- 通过 ComfyUI 节点在现有工作流中调用 Shuttrr 的视频生成
- 让 Claude Code 等 agent 通过 MCP 在本机生成图像、视频和语音

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3:  A Mac-native engine for big video and image models.
> L18: Shuttrr runs the same model in about **14 GB** by reading the weights from your SSD a few blocks at a time,
> L32: - **Plays well with others.** A local HTTP API, an OpenAI-compatible images endpoint and ComfyUI nodes.

## 星数曲线

```mermaid
xychart-beta
    title "sarthakrawool/shuttrr 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3cab5905e823` · [字段定义](../../DATASET.md)*
