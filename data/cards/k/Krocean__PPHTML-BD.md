# Krocean/PPHTML-BD

⭐ 132 · PowerShell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护

**让 AI 把可交互网页嵌进 PPT 放映的 agent 技能**

一个 Claude Code / Codex / Gemini CLI 使用的 agent skill：用自然语言让 AI 将内容写成 HTML 页面并打包成单个 .pptm，在 PowerPoint 幻灯片放映中通过内嵌宏调用 WebView2（Edge 引擎）实时运行网页，支持滚动、动画、Canvas、输入框等浏览器能力；同时提供 .pptx 转 HTML、HTML 转可编辑形状、放映中批注/跳页工具、自动放映检查（doctor/check-html）等脚本。Mac 制作路径需 Python 3.9+，Windows 制作需桌面版 PowerPoint；接收方无需安装任何东西。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- HTML 页面嵌入幻灯片放映，运行于 WebView2（Edge 引擎），无宏环境降级到 Microsoft 365 交互内容或静态图
- 内置 23 种示例页、17 种主题、5 种页面编排模板；支持按 URL/PPT/图片提取设计风格
- .pptx→单文件 HTML、HTML→可编辑形状 .pptx 双向转换脚本
- 自动放映验证：隐藏窗口中逐页检查渲染错误

## 适用场景

- 需要 PPT 文件格式但希望页面能滚动、交互、有动画的演示场景
- 向已有 PPT 的指定幻灯片位置插入现成 HTML 页面
- 把现有 .pptx 转成浏览器可打开的网页版讲稿
- 无服务器、单文件分发给无法安装插件的接收方

## 场景标签

 · 领域:办公/演示工具

## 证据(README 行号)

> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L104: - 슬라이드 쇼가 시작되면 파일 안의 작은 매크로가 **Microsoft Edge 의 엔진(WebView2)** 을 슬라이드 쇼 창 안, HTML 자리 위에 정확히 띄웁니다. 페이지는 파일 안에 들어 있습
> L122: - AI에 제작을 맡기려면 아래 에이전트 중 하나를 사용합니다. 두 제작 경로 모두 터미널에서 직접 실행할 수 있습니다.

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 84 --> 136
    line [88, 98, 104, 105, 118, 132]
```

2026-12-02 88 → 2026-12-07 132（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `493110c85fc2` · [字段定义](../../DATASET.md)*
