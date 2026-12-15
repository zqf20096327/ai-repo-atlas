# Krocean/PPHTML-BD

⭐ 182 · PowerShell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Krocean/PPHTML-BD) · [官网](https://krocean.github.io/ppt-html-examples/) · 个人维护

**把网页 HTML 嵌入 PowerPoint 幻灯片放映的 AI agent 技能**

以 Claude Code / Codex / Gemini CLI 技能形式提供的工具：AI 读取用户文字、数字、表格后生成网页式幻灯片，打包为单个 .pptm 文件，放映时通过宏调起 WebView2（Edge 引擎）在幻灯片位置渲染可滚动、动画、3D、输入框的实时网页；同时打包 Microsoft 365 交互式内容与纯浏览器版 .html，供无宏环境回放。含 23 种示例页、17 种主题、5 种演示结构模板，支持把现有 HTML 嵌入既有 PPT、把 .pptx 转成单文件网页、把 HTML 重绘为可编辑形状的 .pptx，并内置自动放映检查脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 放映中通过 WebView2 宏在幻灯片内运行实时网页，兼容降级到 IE11 引擎或静态图
- 同一 .pptm 跨 Windows/Mac 播放，附带宏受限环境的 Microsoft 365 交互内容与浏览器版 .html
- 支持 .pptx→单文件网页转换、HTML→可编辑形状 .pptx、现有 HTML 嵌入指定幻灯片位置
- 自动在隐藏 PowerPoint 中跑放映逐页检查，并附 doctor.ps1 环境自检

## 适用场景

- 需要交付 PPT 文件但希望页面像网页一样可滚动交互
- 把已有的 React/Vue 构建产物或成品 HTML 嵌入现有演示文稿指定位置
- 无服务器、单文件分发带字体嵌入的交互式演示给未装插件的接收者
- 把旧 .pptx 转成浏览器可直接打开的单页网页

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: AI(Claude Code·Codex·Gemini CLI)에게 "이 내용을 눌러 볼 수 있는 발표 자료로 만들어 줘"라고 말하면 `.pptm` 이 나옵니다.
> L106: - 슬라이드 쇼가 시작되면 파일 안의 작은 매크로가 **Microsoft Edge 의 엔진(WebView2)** 을 슬라이드 쇼 창 안, HTML 자리 위에 정확히 띄웁니다. 페이지는 파일 안에 들어 있습
> L126: |AI|쓰는 프로그램|

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/PPHTML-BD 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 79 --> 191
    line [88, 98, 104, 105, 118, 132, 145, 159, 163, 167, 169, 182]
```

2026-12-02 88 → 2026-12-15 182（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `28b476262353` · [字段定义](../../DATASET.md)*
