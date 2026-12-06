# Krocean/PPHTML-BD

⭐ 118 · PowerShell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护

**让 Claude Code/Codex/Gemini CLI 生成内嵌网页动画的 PPT 技能**

一个面向 AI 编码代理的技能仓库：安装后通过 Claude Code、Codex 或 Gemini CLI 以自然语言生成包含实时 HTML 页面的 .pptm 演示文稿，幻灯片放映中由文件内 VBA 宏调用 WebView2 渲染网页，无宏环境回退到 Microsoft 365 交互式内容或静态图。附带 23 种示例页、17 种主题、5 种页面序列模板，并支持已有 HTML 嵌入、PPTX 转 HTML、HTML 转 PowerPoint 形状、放映中标注/投票/改字。Windows 构建需桌面版 PowerPoint，Mac 构建需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 放映中通过 WebView2 实时渲染网页：滚动、动画、WebGL、输入框均可用
- 单文件交付：无服务器无插件，并附带浏览器可开的 .html 版本
- 23 种示例页、17 种主题、5 种模板（投资路演/季度报告等）
- 自动验证：隐藏放映逐页运行检查并输出截图与问题清单

## 适用场景

- 需要交出 PPT 文件但希望页面像网页一样动起来
- 对现有 PPT 指定页/指定位置嵌入已完成的 HTML 页面
- 把 PPTX 转成手机浏览器也能打开的单文件网页
- 把 HTML 页面重绘为可在 PowerPoint 中编辑的形状 PPTX

## 场景标签

 · 领域:办公/演示工具

## 证据(README 行号)

> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L104: - 슬라이드 쇼가 시작되면 파일 안의 작은 매크로가 **Microsoft Edge 의 엔진(WebView2)** 을 슬라이드 쇼 창 안, HTML 자리 위에 정확히 띄웁니다. 페이지는 파일 안에 들어 있습
> L250: **AI(Claude, GPT, Gemini)에게 PPT 를 만들게 할 수 있나요?**

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 85 --> 121
    line [88, 98, 104, 105, 118]
```

2026-12-02 88 → 2026-12-06 118（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `72bb386ca294` · [字段定义](../../DATASET.md)*
