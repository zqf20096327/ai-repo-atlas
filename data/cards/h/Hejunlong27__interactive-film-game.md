# Hejunlong27/interactive-film-game

⭐ 3 · Python · GPL-3.0 · 推送 2026-11-01 · [GitHub](https://github.com/Hejunlong27/interactive-film-game) · 个人维护 · 中文 README

**把小说或一句话灵感做成可上传 TapTap 的 H5 互动影游**

以 Python CLI（ifg.py）和本地 Web 工作台为主的自动化制作流水线：从改编分析、时长规划、互动剧本、剧情节点图、视觉圣经、分镜到提示词包生成，再调用 RunningHub 云端工作流或本地 ComfyUI 生成图片/视频，最终打包为 TapTap H5 zip 包体。文本阶段为确定性规则引擎而非 LLM，剧本台词润色可通过 openai_compatible 接口可选接入。支持 22 款画风、6 款编剧风格、6 款导演风格，标准模式在 5 处设人工确认点。存档为单槽 localStorage，APK 需另做 WebView 壳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话/小说经 produce 命令自动走完剧本→分镜→提示词→生成→H5 打包全流程
- 支持 RunningHub 工作流/AI 应用/闭源模型与本地 ComfyUI 四类图片视频生成接口
- 22 款画风经统一提示词构建器贯穿人物、场景、分镜、图片、视频任务
- simulate 穷举路径验证每个结局可达，qa 七组自动质检

## 适用场景

- 把一篇短篇改编成分支结局的互动影片游戏
- 不写引擎工程，直接产出可上传 TapTap 的 H5 包体
- 用本地 ComfyUI 工作流批量生成分镜图片和视频片段
- 为互动叙事项目自动生成提示词包与资产台账

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: → 图片/视频提示词 → RunningHub / 本地 ComfyUI 生成 → 打包 → 上传 TapTap
> L111: 它依次完成：创意解析 → 剧本 → 游戏策划 → 剧情节点图 → 视觉圣经 → 人物/场景设计 → 分镜
> L191: |类型|用在哪|需要|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bc660b1e5d99` · [字段定义](../../DATASET.md)*
