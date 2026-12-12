# ethanfel/Discord-ComfyPeeper

⭐ 10 · TypeScript · GPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/ethanfel/Discord-ComfyPeeper) · 个人维护

**Vencord 插件：揭示并运行 Discord 图片内嵌的 ComfyUI 工作流**

以 Vencord user-plugin 形式运行于 Vesktop/Discord 桌面端或浏览器（Tampermonkey 用户脚本），自动检测 Discord 附件（PNG/WebP/MP4/MOV/WebM/MKV/.json/代码块）中嵌入的 ComfyUI 工作流元数据并打标；提供节点图交互预览、参数视图、原始 JSON 查看/保存，可将工作流 POST 到本地或远程 ComfyUI 实例执行，并检查服务器缺失的自定义节点。附加功能包括 .json sidecar 附件上传、IndexedDB 离线工作流库与检索、手动关联媒体和转发。许可证为 GPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 PNG/WebP/MP4/MOV/WebM/MKV 及 .json/代码块中的 ComfyUI 工作流
- 交互式节点图预览与可复制参数视图（seed/steps/cfg/sampler/prompts/LoRAs 等）
- 一键 Queue 到本地或远程 ComfyUI 实例，带服务器兼容性与缺失节点检查
- 本地离线工作流库（IndexedDB）与 .json sidecar 上传防元数据丢失

## 适用场景

- 在 Discord 上查看他人 AI 生成图片所用的 ComfyUI 工作流细节
- 将看到的工作流一键提交到自己的 ComfyUI 服务器复现生成
- 在服务器缺失节点时定位具体缺少哪些自定义节点
- 把含工作流的视频以 sidecar JSON 形式分享以免元数据被剥离

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: A Vencord user-plugin that detects ComfyUI metadata embedded in Discord
> L13: attachments, badges them, and lets you inspect the node graph, copy/save the JSON, or queue the
> L28: - ▶️ **Queue to ComfyUI** — POST the workflow to a running instance, with **one button per configured server** (loc

## 星数曲线

```mermaid
xychart-beta
    title "ethanfel/Discord-ComfyPeeper 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `5d4ff55c025b` · [字段定义](../../DATASET.md)*
