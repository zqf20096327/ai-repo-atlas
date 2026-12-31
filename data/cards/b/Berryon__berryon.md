# Berryon/berryon

⭐ 11 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Berryon/berryon) · [官网](https://berryon.ai) · 组织维护 · 中文 README

**自托管 AI 设计工具：无限画布设计 Agent 与节点式视频创作**

提供无限画布设计工作流与视频画布（Beta）：从产品图出发与 Design Agent 交互生成多个方案并排比稿；视频侧通过节点连接 brief、关键帧与镜头，在分镜板检查剪辑并在时间线上修剪，导出 MP4。支持 Berryon Cloud 与 Docker 自托管两种方式，自托管时无需 GPU 与 API key 即可编辑与导出，添加 FAL/APIMart 媒体 key 后启用图像视频生成，OpenAI/Anthropic/DeepSeek key 启用 Design Agent。数据存于 PostgreSQL 与 RustFS，许可为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无限画布设计工作流与 Design Agent 交互比稿
- 节点编辑器 + 分镜板 + 时间线的视频创作流程
- Docker 自托管 BYOK，浏览器内导出 MP4
- 一个媒体 key 同时支持图像与视频生成

## 适用场景

- 从一张产品照片生成并比较多套品牌宣传方案
- 以分镜与时间线方式逐镜头制作短片
- 本地 Docker 自托管、自带 API key 进行图像视频生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source alternative to Lovart + TapNow**
> L20: Start with a single photo of a pair of headphones. Ask the **Design Agent** for three lighting setups. Compare them
> L28: Hold on the batter’s gaze for **1.25 seconds**. Cut wide for the **3.75-second** swing. Connect the brief, keyframe

## 星数曲线

```mermaid
xychart-beta
    title "Berryon/berryon 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 12
    line [3, 9, 11, 11]
```

2026-12-25 3 → 2026-12-31 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0a17e221270e` · [字段定义](../../DATASET.md)*
