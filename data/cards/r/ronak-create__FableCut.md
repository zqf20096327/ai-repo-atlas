# ronak-create/FableCut

⭐ 870 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护

**可被 AI agent 驱动的浏览器非线性视频编辑器**

在浏览器中运行的 Premiere 风格非线性视频编辑器，将整个时间线暴露为一个 JSON 文档（project.json），人可编辑、agent 可通过 MCP/REST 工具写入，UI 经服务器推送约 150 ms 热重载，人与 agent 可同时编辑同一时间线并按属性合并变更；agent 的改动是独立的一步撤销，编辑关键节点自动保存版本。零 npm 依赖，node server.js 即可运行；语音转录由浏览器内 Whisper 完成，音频不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间线即接口：project.json 描述媒体、片段、轨道、特效、关键帧与转场
- MCP + REST 工具集（patch_project/auto_duck/denoise/clips 等），agent 与人并行编辑并按属性合并
- 浏览器内 Whisper 转录与文本化剪辑、逐词字幕、SRT/WebVTT 导入导出
- 多轨剪辑、混音台、LUFS 归一化、降噪、静音切除、节拍对齐、Reframe 与 Highlights

## 适用场景

- 让 Claude Code / Claude Desktop 通过 MCP 帮我剪视频，同时在浏览器里看时间线实时更新
- 把长播客/访谈一键切成竖屏短视频并加逐词字幕
- 在浏览器里做混音、降噪、静音切除和节拍对齐
- 手机/平板上触摸操作编辑并导出多画幅序列

## 场景标签

 · 领域:视频编辑/创作工具

## 证据(README 行号)

> L20: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L22: from the UI, or let an AI agent (Claude Code, Claude Desktop, or anything that
> L33: **project file is the interface**. `project.json` describes media, clips,

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 820 --> 874
    line [824, 829, 833, 837, 838, 841, 843, 844, 847, 849, 852, 853, 854, 856, 861, 864, 866, 867, 870]
```

2026-11-27 824 → 2026-12-26 870（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ede621a67a51` · [字段定义](../../DATASET.md)*
