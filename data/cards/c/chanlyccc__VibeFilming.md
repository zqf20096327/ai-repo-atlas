# chanlyccc/VibeFilming

⭐ 125 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/chanlyccc/VibeFilming) · [官网](https://chanlyccc.github.io/VibeFilming/) · 个人维护 · 中文 README

**面向音乐视频创作者的 AI 导演工具，生成卡点剪辑与歌词字幕**

VibeFilming 2.0 把音乐、素材与剧本放入同一条制作流程：分析音频与画面后生成剧本，Director Plan 为每个镜头选择素材、视频模型（Seedance）或代码渲染器（Blender、Three.js、WebGL），最终用 FFmpeg 本地合成并导出 MP4、SRT 与离线放映包。用户可上传自己的歌曲，通过自然语言 brief 描述镜头意图，并按帧对比反馈修改前后的版本。运行需 macOS 或 Linux、Python 3.10–3.13，并配置方舟（ark）API key；另提供免云端 key 的本地测试示例。代码采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频与画面分析汇总为 analysis.json 后生成剧本与逐镜 Director Plan
- 每镜可选 Seedance 视频模型或 Blender/Three.js/WebGL 代码渲染
- FFmpeg 本地合成，导出 MP4、SRT 与离线放映包
- 按帧 A/B 对比反馈修改前后版本

## 适用场景

- 上传一首歌生成分镜、预定切点与完整 MV
- 对特定秒数的卡点效果提出反馈并逐帧改片
- 用已有视频素材与歌词制作节拍剪辑

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L48: 在生成的 `vibefilming.config.json` 里填一次 **`ark.api_key`**，即可供已开通的方舟文本、视觉、Seedream 和 Seedance 模型共用。运行 `.venv/bin/python 
> L52: Studio 会把音频和画面分析汇总到 `analysis.json`，再写剧本。Director Plan 为每镜选素材、视频模型或代码渲染器。你可以在画布里检查它为什么这么选，最后导出 MP4、SRT 和离线放映包。制作流程 

## 星数曲线

```mermaid
xychart-beta
    title "chanlyccc/VibeFilming 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 41 --> 133
    line [48, 100, 121, 119, 123, 122, 125, 126, 121, 125, 125]
```

2026-12-09 48 → 2026-12-24 125（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d06d5f60a1b2` · [字段定义](../../DATASET.md)*
