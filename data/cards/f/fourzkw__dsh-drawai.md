# fourzkw/dsh-drawai

⭐ 1,161 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/fourzkw/dsh-drawai) · [官网](https://fourzkw.github.io/dsh-drawai/) · 个人维护 · 中文 README

**DeepSeek Harness 插件：AI 生成可编辑画布/动画/剪辑工程**

DeepSeek Harness（DSH）的视觉创作插件：用户与 AI 在同一份 .drawai 工程中绘制流程图、架构图、海报，制作 MG 动画与多轨视频剪辑，支持选区级局部修改与撤销 AI 改动，可导出 SVG、PNG、MP4 与剪映草稿。提供创作中心课程、15 支风格样片放映室与离线作品预览；视频运行时与 FFmpeg 首次按需下载数百 MB。安装依赖 DSH 0.3.x，通过 dsh plugin 命令分别装到桌面版或 Web 版 profile；目前暂停文生图，插件界面为简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 AI 共编同一份可编辑 .drawai 工程，支持选区级修改与撤销 AI 改动
- 导出 SVG、PNG、MP4 及剪映多轨草稿
- 创作中心提供课程与 15 支风格样片，可按风格创建
- .drawio 旧文件首次打开自动生成 .drawai 兼容副本

## 适用场景

- 用对话生成流程图、架构图和海报后手工微调
- 制作 MG 动画或产品演示并导出 MP4
- 用实拍素材剪短片并导出剪映草稿继续编辑

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: 用对话画流程图、做动画、剪视频，再亲手调整细节。你和 AI 编辑同一份 `.drawai` 工程。比如你把海报上的「第二杯半价」改成「全场八折」，再让 AI 只放大这一行，店名、日期和插画都留在原位。
> L42: |流程图、架构图、海报|拖动节点、双击改字、调整连线和图层，或让 AI 只改选区|SVG、PNG|
> L86: 先让 AI 用 `motion_setup` 的 `status` 检查环境，缺什么再用 `prepare` 准备。运行时与 FFmpeg 首次下载约数百 MB，之后复用缓存。只画图可以跳过。

## 星数曲线

```mermaid
xychart-beta
    title "fourzkw/dsh-drawai 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1060 --> 1170
    line [1069, 1098, 1109, 1130, 1145, 1161]
```

2026-12-14 1,069 → 2026-12-20 1,161（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1353e34bb4b0` · [字段定义](../../DATASET.md)*
