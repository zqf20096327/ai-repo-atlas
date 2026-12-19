# xiaoranlingfeng/ppt-master-zit

⭐ 193 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/xiaoranlingfeng/ppt-master-zit) · 个人维护 · 中文 README

**本机 ComfyUI 配图的 PPT 生成技能，产出可编辑 PPTX**

ppt-master v6.11.0 的 fork，整条可编辑 PPTX 生成工作流与上游一致，差异在于把 AI 配图后端替换为本机 ComfyUI：默认 Qwen-Image-2.1 文生图（7B DiT int8 + Qwen3-VL 8B int8，原生 RGBA），可按 deck 切换 MOSS-Image SFT 与 Z-Image Turbo。通过 D0–D9 访谈门禁逐项确认大纲、页数、动效与模型选择，导出后经 PDF 逐页渲染校验，支持 manifest 断点续跑与参考图 DAG 排序。以 agent 技能目录形式安装，无需 API Key。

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

- 三个本地 ComfyUI 工作流可按 deck 通过 COMFY_MODEL 切换
- ComfyUI 未运行时自动启动集成包并可打开 Web UI
- manifest 签名续跑：编辑单个 prompt 不必重渲整套 deck
- 导出后经 soffice 转 PDF 并用 pymupdf 逐页校验

## 适用场景

- 在个人机器上离线生成带 AI 配图的可编辑演示文稿
- 不希望 prompt 离开本机的隐私敏感配图场景
- 需要用参考图控制版面留白与透明 PNG 素材的幻灯片制作

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L11: **PPT Master + local ComfyUI image backend.** This is a personal-machine fork of ppt-master (v6.11.0 + `f266a329`, 
> L18: |Generation engine|cloud models|local ComfyUI = **Qwen-Image-2.1** (7B DiT int8 + Qwen3-VL 8B int8, native RGBA) by

## 星数曲线

```mermaid
xychart-beta
    title "xiaoranlingfeng/ppt-master-zit 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 174 --> 195
    line [175, 177, 180, 181, 182, 185, 188, 189, 190, 191, 193, 194, 193, 193]
```

2026-11-20 175 → 2026-12-19 193（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bfc3f8b2380` · [字段定义](../../DATASET.md)*
