# nanxfu/aigc-studio

⭐ 37 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/nanxfu/aigc-studio) · [官网](https://aigc-studio-8rj.pages.dev/) · 个人维护 · 中文 README

**本地桌面 AIGC 工作台：出图/视频/3D 与游戏素材加工**

基于 Electron 的桌面 AIGC 创作客户端，覆盖灵感墙找图、文生图、局部重绘/扩图/放大、图生视频与图生 3D，并提供 8 项本地资产工坊（像素对齐、序列帧切片、PBR 拆解、SVG 转换等）。推理算力可在本机 GPU、Kaggle/Colab 免费额度、Vast.ai/SaladCloud 按秒云卡、私有 Worker 与商业 API 之间切换，作品与参数存本地。内置 MCP Server 暴露 14 个工具供 Cursor/Claude 等客户端调用。Windows 提供安装包，macOS/Linux 走源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8 项本地资产工坊：像素对齐、序列帧切片、PBR 材质拆解、SVG 矢量转换等
- 算力按任务插拔：本机 GPU / Kaggle、Colab 免费额度 / 按秒云卡 / 商业 API
- 内置 MCP Server（14 工具、4 工作流模板），支持配置写入 Cursor、Claude Desktop 等
- 队列空闲自动关停云卡、云端实例退出前核验清零等费用护栏

## 适用场景

- 零独显时用 Kaggle 免费额度试玩开源生图模型
- 给独立游戏批量产出像素图、序列帧与 PBR 贴图
- 在 Cursor / Claude 里通过 MCP 直接生成配图落到项目目录

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **装在自己电脑上的个人 AIGC 创作工作台——作品、素材库与后期留在本地，算力按任务插拔。**
> L8: 免配 Python、PyTorch 或 ComfyUI，安装包打开即用。轻任务直接跑本机显卡，重任务按需借云卡或 API，用完自动关机；从找灵感、出图、局部改、转视频/3D 到后期交付，全部收在同一个本地工作区里。
> L93: |**本机 GPU**|日常离线生图、局部重绘与本地工坊|无额外费用|支持 AMD / Intel / Nvidia（Vulkan / CUDA），首次启动自动检测显卡与磁盘推荐入门模型，数据不出本机|

## 星数曲线

```mermaid
xychart-beta
    title "nanxfu/aigc-studio 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23"]
    y-axis "stars" 24 --> 38
    line [25, 26, 27, 29, 30, 31, 35, 36, 37, 37]
```

2026-11-29 25 → 2026-12-23 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5985976b9399` · [字段定义](../../DATASET.md)*
