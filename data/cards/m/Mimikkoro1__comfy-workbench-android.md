# Mimikkoro1/comfy-workbench-android

⭐ 16 · Kotlin · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Mimikkoro1/comfy-workbench-android) · 个人维护 · 中文 README

**给 ComfyUI 用户的安卓出图客户端：手机提交工作流出图**

原生 Android（Kotlin + Jetpack Compose）应用，直连用户自己部署的 ComfyUI（HTTP + WebSocket，无云端中转）。自带 6 个内置模板开箱出图，也可导入 API 格式工作流 JSON，把提示词、种子、尺寸、参考图/视频映射为手机控件。支持队列、断线任务保留、前台服务后台生成、画廊浏览、LoRA 调节、反推提示词文本展示与提示词库。不做节点编辑，节点结构留在电脑端；高级抽卡需另跑 gacha-server-lite 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直连自有 ComfyUI，HTTP + WebSocket 实时进度，数据不经云端
- 6 个内置模板开箱即用，支持导入 API 格式自定义工作流
- 任务提交前落库，断线后队列与历史可查，前台服务锁屏不中断
- 支持 LoRA 开关/强度、参考视频槽、反推提示词与提示词库

## 适用场景

- 人不在电脑前用手机提交已调好的工作流出图、图生图、图生视频
- 把 ComfyUI 工作流变成家人朋友也能操作的简单面板
- 内网或外网多台 ComfyUI 服务器之间切换出图

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: **Comfy工作台** 是一个原生 Android（Kotlin + Jetpack Compose）应用。自带 6 个内置模板，开箱就能出图；也可以把自己的 ComfyUI 工作流导出成 API 格式导进来。参数变成几个输入框
> L29: - **直连你的 ComfyUI**：HTTP + WebSocket，实时进度，没有云端中转。提示词、参数、图片只经过手机和你自己的机器

## 星数曲线

```mermaid
xychart-beta
    title "Mimikkoro1/comfy-workbench-android 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-01 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7997a367a998` · [字段定义](../../DATASET.md)*
