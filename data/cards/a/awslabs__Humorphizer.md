# awslabs/Humorphizer

⭐ 8 · JavaScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/awslabs/Humorphizer) · 组织维护

**帮设计师把工具型 AI 原型改造成队友型体验的 Kiro/Claude Code/Codex 技能**

以技能包形式安装到 Kiro CLI、Claude Code、Codex 三种 harness 的设计辅助工具：录制设计师演示 AI 原型的过程（浏览器事件、光标停顿、语音旁白），生成基于证据的「工具 vs 队友」评审报告，并逐步改造原型。内置 doctor 自检安装七项运行前提（Playwright、ffmpeg、whisper.cpp、Tesseract 等），转录、OCR、分析全部本地运行，仅评审文本发给所选 harness 的模型供应商。声明为原型设计用途，未做生产级安全测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制演示并生成证据背书的 tool-vs-teammate 评审（三种模式）
- 转录（whisper.cpp）、OCR（Tesseract.js）、分析全部本地运行
- 十余个子命令分 Setup/Teach/Build/Evaluate/Refine/Transform 六族
- 支持 skills CLI 一键安装到三种 harness 或手动复制技能文件夹

## 适用场景

- 演示 AI 原型后获得「是否像队友」的评审报告
- 把录屏视频交给技能做异步评审与逐帧取证
- 为现有 AI 交互原型补充主动性、可逆性、透明度等队友特性

## 场景标签

 · 领域:AI 应用设计/开发辅助

## 证据(README 行号)

> L3: > A portable Kiro / Claude Code / Codex skill that helps designers turn AI experiences that act like tools into ones
> L5: Humorphizer captures a walkthrough of a coded AI prototype (browser events, cursor hesitations, voice narration) whi
> L12: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/Humorphizer 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 9
    line [3, 5, 7, 8, 8]
```

2026-12-05 3 → 2026-12-14 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `957a705e0e32` · [字段定义](../../DATASET.md)*
