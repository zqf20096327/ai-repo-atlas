# nanxfu/aigc-studio

⭐ 38 · JavaScript · 推送 2026-12-25 · [GitHub](https://github.com/nanxfu/aigc-studio) · [官网](https://aigc-studio-8rj.pages.dev/) · 个人维护 · 中文 README

**本地 AIGC 桌面工作台：出图/视频/3D 到游戏素材交付**

Electron 桌面客户端，免配 Python/PyTorch，安装包打开即用。覆盖灵感墙选图、提示词组词（内置 30,199 条双语标签）、局部重绘/扩图/放大、图生视频与图生 3D，以及像素对齐、序列帧切片、PBR 拆解等 8 项本地资产工坊。算力可插拔：本机 GPU（Vulkan/CUDA）、Kaggle/Colab 免费额度、按秒云卡、私有 Worker 或商业 API。限制：macOS/Linux 仅源码运行，Windows 未购代码签名证书，部分接入模型为非商用许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP Server（14 工具 + 4 工作流模板），可写入 Cursor/Claude 等客户端配置
- 按需切换算力：本机显卡 / Kaggle·Colab / Vast.ai·SaladCloud / 私有 Worker / 商业 API
- 资产工坊 8 项工具本机离线运行，支持批量跑流水线并打包 ZIP
- 作品、meta.json 与 API Key 全部留在本地，密钥经系统密钥库加密

## 适用场景

- 零独显电脑借助 Kaggle 免费额度试玩开源生图模型
- 给独立游戏批量产出像素画、序列帧与 PBR 贴图
- 在 Cursor 里通过 MCP 直接生图并落盘到项目目录
- 一张图从生成、重绘到转视频/3D 在同一工作区完成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **装在自己电脑上的个人 AIGC 创作工作台——作品、素材库与后期留在本地，算力按任务插拔。**
> L8: 免配 Python、PyTorch 或 ComfyUI，安装包打开即用。轻任务直接跑本机显卡，重任务按需借云卡或 API，用完自动关机；从找灵感、出图、局部改、转视频/3D 到后期交付，全部收在同一个本地工作区里。
> L93: |**本机 GPU**|日常离线生图、局部重绘与本地工坊|无额外费用|支持 AMD / Intel / Nvidia（Vulkan / CUDA），首次启动自动检测显卡与磁盘推荐入门模型，数据不出本机|

## 星数曲线

```mermaid
xychart-beta
    title "nanxfu/aigc-studio 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 26 --> 39
    line [27, 29, 30, 31, 35, 36, 37, 38, 38]
```

2026-12-04 27 → 2027-01-02 38（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `41d1fd158c38` · [字段定义](../../DATASET.md)*
