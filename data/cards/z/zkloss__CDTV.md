# zkloss/CDTV

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/zkloss/CDTV) · [官网](https://github.com/zkloss/CDTV/releases/latest) · 个人维护 · 中文 README

**面向短剧创作者的本地 AI 漫剧/短剧自动化制作桌面客户端**

基于 Vue 3、pywebview、Python 与 Playwright 的 Windows 桌面应用，覆盖项目管理、剧本导入与 AI 重构、导演分镜编排、视频批量生成与整集缝合导出的制作流程。内置 1 位总导演 + 12 位副导演的模块化提示词引擎与 48 套影视规则库，通过 M1 Wireline 表强制 1:1 分镜提取。模型不内置：四类（文本/图片/视频/音频）模型 API 由用户在设置中心自行配置，项目数据存于本机 SQLite。许可为 PolyForm 非商业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置导演引擎：1 位总导演 + 12 位副导演分工，48 套影视规则库
- M1 Wireline 线表机制强制 1:1 分镜提取，支持首尾帧继承与整集缝合导出
- 支持 Markdown/TXT/Word/PDF/Excel/CSV/JSON 剧本导入与 AI 重构为结构化分镜
- 文本/图片/视频/音频四类模型 API 均由用户在设置中心自定义配置

## 适用场景

- 把小说或粗剧本重构为工业级分镜表并批量生成短剧视频
- 制作多集连续短剧，自动继承尾帧保持镜头衔接一致
- 制作火柴人/极简科普类短视频，风格模板一键直出
- 管理提示词、人物/场景/道具素材并跨分镜复用

## 场景标签

`提示工程` `浏览器自动化` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: 一个使用 Vue 3、pywebview、Python 和 Playwright 构建的本地桌面应用，面向 AI 漫剧与短剧制作全流程自动化。将项目管理、素材整理、视听导演分镜编排、视频生成与任务调度整合到统一工作区，减少重复配置与
> L73: > 当前实现：`/ai/image` 支持 OpenAI 兼容的图片生成和参考图编辑；`/ai/audio` 支持 MiniMax 音色设计及试听音频；`/ai/video` 支持 Seedance 任务提交、查询和成片保存；`/
> L44: - **模型管理与工作流接入**：文本 / 图片 / 视频 / 音频四类模型配置，内置 AutoDL ComfyUI、RunningHub、LiblibAI、ComfyUI 原生与自定义工作流模板，一键填入并从 API 自动拉取远

## 星数曲线

```mermaid
xychart-beta
    title "zkloss/CDTV 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c0d5922f02c0` · [字段定义](../../DATASET.md)*
