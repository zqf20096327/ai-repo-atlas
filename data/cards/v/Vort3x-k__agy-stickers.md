# Vort3x-k/agy-stickers

⭐ 5 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Vort3x-k/agy-stickers) · [官网](https://hol.org/registry/plugins/vort3x-k%2Fagy-stickers) · 个人维护 · 中文 README

**Google Antigravity 的本地表情包/梗图斗图 MCP 插件**

面向 Google Antigravity 用户的 MCP App 插件：导入本地表情包文件夹后，经 4 级像素去重与 16 合 1 免 API Key 视觉打标（4×4 PNG 拼图一次识读）建立可检索图库；AI 回复时通过静默 hook 以 0 图片 token/0 工具卡自动附表情，用户端经 Alt+E 弹窗或中英文打字联想发送 GIF。支持 BYOK 视觉 API、本地 Ollama、纯手动队列三种打标模式，数据全部留在本地，MIT 许可，附带 62 项测试与 5 平台 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 自动回表情：静默 hook，0 图片 token、0 工具卡
- 16 合 1 免 Key 视觉打标与 GIF 2×2 关键帧采样
- 4 级像素去重，支持 PNG/JPG/GIF/WebP/ZIP 拖拽导入
- 零改动核心插件：Sidecar+CDP 或 SHA-256 可逆 ASAR 桌面通道

## 适用场景

- 在 Antigravity 对话里让 AI 用我自己的表情包自动斗图
- 把本地表情包文件夹批量打标、去重建库
- 打字联想或 Alt+E 快速发送原速 GIF

## 场景标签

 · 领域:IDE/AI 工具插件

## 证据(README 行号)

> L21: **AGY Stickers** brings **bidirectional meme & GIF chat** to **Google Antigravity** using your own local collection
> L23: Drop in a local meme folder for **4-stage pixel dedup** and **16-in-1 no-key vision tagging** (16 images packed int
> L118: |**Pure Manual Queue**|Zero-AI setups and hand-crafted cues|`0` quota / `$0` / `0` AI calls|Click **Manual Queue**

## 星数曲线

```mermaid
xychart-beta
    title "Vort3x-k/agy-stickers 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `572a3a8bc667` · [字段定义](../../DATASET.md)*
