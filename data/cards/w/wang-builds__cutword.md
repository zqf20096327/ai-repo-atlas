# wang-builds/cutword

⭐ 6 · Swift · MIT · 推送 2026-11-26 · [GitHub](https://github.com/wang-builds/cutword) · [官网](https://github.com/wang-builds/cutword/releases/latest) · 个人维护 · 中文 README

**给口播创作者的本地离线文字剪辑工具：删字即剪视频**

纯 Swift 编写的 macOS 口播视频剪辑工具，提供桌面 App 与无头命令行 cutword：基于系统内置离线语音识别将口播转成可编辑文字，删除文字即删除对应视频片段；自动切除静音气口、标红 NG 重录句、剔除中英口癖词，并生成同音字修正后的烧录字幕。导出三路：高亮字幕 MP4、纯净 MP4 + 校准 SRT、无损 FCPXML。仅支持 Apple Silicon 与 macOS 14+，MIT 开源，另提供 Agent Skill 文件供 AI 编程助手调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文字删除即剪辑，基于 Apple Silicon 系统离线语音识别引擎，0 API Key、100% 本地
- 自动切除 ≥0.45s 静音气口、识别 NG 重录废句、剔除口癖水词
- 三路导出：高亮字幕 MP4、MP4+SRT、无损 FCPXML 时间轴
- 内置 CLI 与 SKILL.md，可接入 Claude Code / Cursor 等 Agent

## 适用场景

- 剪掉口播视频里的换气停顿、口癖词和说错重录的废句
- 为精剪后的视频生成可导入剪映/FCP/达芬奇的校准 SRT 字幕
- 用命令行批量自动化处理口播视频
- 通过 AI 编程助手用一句话完成口播精剪

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: 纯原生 Swift 6 打造 · 安装包仅 **2.2 MB** · 0 Python · 0 模型下载 · 0 API Key · 100% 本地离线
> L29: |**CutWord · 剪字（本项目）**|直接调用 Apple Silicon 系统内置神经网络语音引擎与硬件编解码，**整个 App 仅 2.2 MB**，双击即用、断网可跑、永久免费开源|
> L51: > **系统要求**：Apple Silicon Mac（M1 / M2 / M3 / M4 / M5），系统版本 **macOS 14 (Sonoma) / 15 (Sequoia) / 26+ 全兼容**（`macOS 26+

## 星数曲线

```mermaid
xychart-beta
    title "wang-builds/cutword 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-11-29 6 → 2026-12-01 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eaa22e702a24` · [字段定义](../../DATASET.md)*
