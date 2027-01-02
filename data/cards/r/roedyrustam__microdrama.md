# roedyrustam/microdrama

⭐ 3 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/roedyrustam/microdrama) · [官网](https://github.com/roedyrustam/microdrama) · 个人维护

**AI 微短剧/真人视频的提示词生产与校验系统，自身不生成媒体**

一套以 Python CLI 与 Markdown 工作流组织的 AI 视频制作系统：7 道制作关卡产出剧本、镜头表与图像/视频提示词，25/32 点校验器自动检查镜头冲突、剧本与提示词奇偶性、对话数字、口播速度等；支持生成 board.html 本地制作面板、JSON 导出、ffmpeg 剪切分析与 Whisper 处理。系统本身不生成任何媒体（L23 明确声明），产出文本与面板供用户复制到外部 AI 视频/图像服务使用，并提供 Gemini、Claude、Codex 等平台的插件/技能安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 关卡工作流与确定性校验器（镜头冲突、奇偶性、口播速度、模板化用词等 25+ 检查项）
- 多模型导出器：Google Flow、Kling、Seedance、Veo 3.1、Sora 2、Runway Gen-4.5、ComfyUI 的提示词映射与 SRT/WebVTT/EDL 导出
- MCP Server v2（15 个工具）与 microdrama-director 子代理编排关卡流程
- dissect_video.py 用 ffmpeg 剪切分析与 24 种缺陷症状诊断

## 适用场景

- 用 AI 视频服务制作微短剧时保持角色与场景一致性
- 在消耗生成额度前对剧本与提示词做确定性校验
- 生成失败后对片段做症状诊断并版本化修复提示词

## 场景标签

`提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Rancang film & microdrama AI layaknya produksi sungguhan — dengan Modular Stdlib Engine (`microdrama_pkg`), Verifi
> L23: Microdrama **tidak menggenerate media sendiri**. Anda memperoleh berkas teks terverifikasi plus **`board.html`** (S

## 星数曲线

```mermaid
xychart-beta
    title "roedyrustam/microdrama 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `892e509e6f30` · [字段定义](../../DATASET.md)*
