# JGRFW/ComfyUI-Studio

⭐ 4 · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/JGRFW/ComfyUI-Studio) · [官网](https://www.aigcsi.cn) · 个人维护 · 中文 README

**Windows 桌面 AI 创作客户端：文生图、修图、文生视频一套界面**

ComfyUI Studio 是面向个人创作者的 Windows 桌面客户端，将本地 ComfyUI 推理封装为免操作节点的界面，覆盖文生图、图像编辑与局部重绘、文生视频、首尾帧、多参考融合与分段长视频续写。程序自动检测并拉起本机 ComfyUI，把显存预算映射为后端启动参数，也可切换 MiniMax 云端 API 出图出片。支持 LoRA 挂载、中英双语界面；本地模式需自装 ComfyUI，授权禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个工作区共用素材、参数与成果库：生图/编辑/文生视频/首尾帧/多参考/分段长视频
- 自动拉起本地 ComfyUI 并按显存预算翻译为 --novram/--lowvram 等后端参数
- 分段长视频以上段尾部 latent 续写，支持跨段曝光锁定与整片放大
- 本地/云端双引擎：离线 ComfyUI 或 MiniMax API 按需切换

## 适用场景

- 不碰命令行在本地出图、修图、生成短视频
- 分段续写生成几十秒不跳帧的长片
- 断网或显存吃紧时切云端 API 继续创作
- 用多张参考图做换装、换场景的图像编辑

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L18: ComfyUI Studio 是一个 Windows 桌面客户端，把 ComfyUI 的本地推理能力收进一套为「出片」设计的界面里。左侧写提示词、选比例分辨率，右侧直接看画面一帧帧长出来；图片、视频、局部重绘、长片续写都在同一个窗
> L20: 它自带引擎调度：检测本机 ComfyUI 有没有在跑，没有就静默拉起；任务结束随程序一起收掉，不给你留一个占着 8188 端口的孤儿进程。除了本地模型，也可以切到 MiniMax 云端，用 API Key 直接出图出片——断网、没

## 星数曲线

```mermaid
xychart-beta
    title "JGRFW/ComfyUI-Studio 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-12-14 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ae3bf1a3be87` · [字段定义](../../DATASET.md)*
