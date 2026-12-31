# whiteboxlab/whitebox-live2d

⭐ 17 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/whiteboxlab/whitebox-live2d) · 组织维护 · 中文 README

**给 VTuber/创作者：一张角色图生成 Live2D 皮套与 Cubism 5 模型**

以开源 Agent Skill 形式封装的 Live2D 皮套制作流水线：输入一张静态角色插画，经 AI 拆层生成 30+ 透明部件，自动完成质检、亚像素对齐、分层 PSD 合成，并配合 PSD2Live 编译 Cubism 5 .moc3 模型。提供 4 种 Nano Banana 3 接入路线（AI Studio API Key、Google Flow 浏览器自动化、其他自动化工具、纯手工复制提示词）。产物覆盖 OBS 面捕口播、网页嵌入吉祥物、桌面小人、表情包与 VTube Studio 场景。需配合外部 Agent（Claude Code 等）运行，产物体验依赖浏览器端 WebGL2 与 MediaPipe 面捕。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种生图接入路线：API Key、Google Flow 自动化或纯手工提示词
- 拆层质检链：Alpha 校验、去白晕、FFT 相位对齐、IoU 热力图
- 纯 Python 写入 PSD 多图层，零 C 编译依赖
- 端侧 52 点 MediaPipe 面捕与麦克风实时口型，纯静态 HTML+WebGL2 嵌入

## 适用场景

- OBS 直播/录教程时不露脸，用摄像头面捕驱动皮套
- 给个人网站加一个眼神追随鼠标的活体吉祥物
- 导出 8 套透明 PNG 表情包并生成 VTube Studio 模型

## 场景标签

 · 领域:虚拟形象/内容生成工具

## 证据(README 行号)

> L3: > **一张静态角色图 + 一个 Google 会员，端到端做出全场景 60fps Live2D 互动皮套（OBS 口播 / 官网活体吉祥物 / 桌面小人 / 表情包 / 3D 透明胶片层叠拆层与纯轮廓实时变形网格）+ 标准分层 P
> L19: **`whitebox-live2d`** 把整条流水线封装成一个开箱即用的开源 Agent Skill（支持 Antigravity / Claude Code / Codex / OpenCode 等任意 Agent）：
> L31:  - **标准分层 PSD + 真 `.moc3` 进 VTube Studio**：同一套透明图层自动合成规范 PSD，直接喂给免费开源的 **PSD2Live** 编译标准 Cubism 5 `.moc3` 模型，丢进 Ste

## 星数曲线

```mermaid
xychart-beta
    title "whiteboxlab/whitebox-live2d 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 18
    line [4, 13, 14, 15, 17, 17]
```

2026-12-18 4 → 2026-12-31 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3e693aa5d395` · [字段定义](../../DATASET.md)*
