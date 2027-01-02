# ShaoDingBao/ComfyUI-MoBack

⭐ 126 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ShaoDingBao/ComfyUI-MoBack) · [官网](https://orange-3dv-team.github.io/MoBack/) · 组织维护

**ComfyUI 节点：4 步无掩码替换视频背景并重新打光**

MoBack-Turbo 模型的官方 ComfyUI 节点插件，提供文本引导背景替换、参考图背景替换、关键帧传播三种视频编辑工作流（Task A/B/C），4 步内完成且无需掩码。提供 5 个节点：模型加载器（分片/单文件）、视频编辑、锚帧提取、内存缓存清理；支持 FP8 与 BF16 权重、auto 内存模式按 GPU 显存分层（12GB 起可跑，建议搭配 FP8）。通过 ComfyUI-Manager 或 git clone 手动安装，依赖 Qwen3-VL 与 Wan 2.1 VAE 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 步无掩码完成视频背景替换与主体重新打光
- 三种编辑模式：文本引导、参考图背景、关键帧传播
- FP8/BF16 双精度权重，auto 内存模式适配 12GB 起的多档显存
- 提供 3 个即用工作流与 FP8 权重校验脚本

## 适用场景

- 给实拍视频换背景并重新给主体打光
- 用 1–3 张参考图替换视频背景
- 剪辑关键帧后让效果传播到整段视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L12:  Replace video backgrounds and relight subjects in four steps, without a mask.
> L93: |**`MoBack-Turbo Video Edit`**|Runs 4-step Task A, B, or C video background replacement. Accepts and outputs both `

## 星数曲线

```mermaid
xychart-beta
    title "ShaoDingBao/ComfyUI-MoBack 星数(近 16 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 137
    line [7, 15, 21, 32, 54, 63, 83, 88, 98, 104, 119, 122, 123, 124, 126, 126]
```

2026-12-12 7 → 2027-01-02 126（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a7e7edc10067` · [字段定义](../../DATASET.md)*
