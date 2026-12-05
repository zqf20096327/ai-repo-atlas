# Krocean/PPHTML-BD

⭐ 105 · PowerShell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护

**让 PPT 幻灯片内嵌可交互网页的 AI agent 技能**

以 agent skill 形式提供的一组 PowerShell/Python 脚本：将 HTML 页面打包进 .pptm 文件，在 PowerPoint 放映时通过宏加载 WebView2（Edge 引擎）在幻灯片原位渲染网页，滚动、动画、输入框等浏览器能力均可在放映中使用；不支持时回退到 IE11 引擎或静态图，并附带可在浏览器打开的 .html 版本。支持由 Claude Code、Codex、Gemini CLI 以自然语言驱动生成与修改，也可不经 AI 直接运行脚本；提供主题/示例页、设计模仿、PPT 转 HTML、放映中批注编辑与自动检查等脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 放映时经宏 + WebView2 在幻灯片内原位运行 HTML 页面，无服务器与插件
- 同一 .pptm 跨 Windows/Mac 放映，Mac 走 Microsoft 365 交互式内容路径
- 支持 Claude Code / Codex / Gemini CLI 自然语言生成与修改，也可直接用脚本
- 含 doctor.ps1 环境自检与放映自动验证脚本

## 适用场景

- 在演示文稿里放入可滚动、可点击交互的网页内容
- 用自然语言让 AI 生成并修改互动式演示材料
- 把已有的 HTML 页面（含 React/Vue 构建产物）逐页放进 PPT
- 将 .pptx 转成可在浏览器播放的单文件 HTML

## 场景标签

 · 领域:办公/演示工具

## 证据(README 行号)

> L18: PowerPoint 슬라이드 쇼 안에서 요즘 웹 페이지가 그대로 움직입니다. 스크롤, 애니메이션, 유리 효과, 3D, 캔버스, 입력창까지 브라우저에서 되는 것은 슬라이드 위에서도 됩니다.
> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L171: AI 없이 직접 쓸 수도 있습니다.

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 87 --> 106
    line [88, 98, 104, 105]
```

2026-12-02 88 → 2026-12-05 105（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `be221c1a5cc8` · [字段定义](../../DATASET.md)*
