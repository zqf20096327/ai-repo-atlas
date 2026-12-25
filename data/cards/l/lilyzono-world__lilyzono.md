# lilyzono-world/lilyzono

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lilyzono-world/lilyzono) · 个人维护

**翻译漫画/韩漫/条漫的 Windows 桌面应用，语音或文字指令操作**

面向 Windows 10/11 的开源漫画翻译应用，含三个部分：LilyDive 用语音/文字指令驱动翻译流程（简单指令本地按 UI 名称解析，复杂指令交给 Agent 标签页连接的模型并逐步确认执行）；Studio 提供检测与 OCR、抹除文字并重绘背景、翻译、排版、批量处理及手动调整（图层、查找替换、术语表），支持打开 CBZ/ZIP/PDF/PSD 等、导出 PNG/PSD/CBZ 等；Companion 在原阅读窗口上叠加显示翻译。检测/OCR/抹除/排版与语音识别全部本地运行、模型下载后可离线，翻译可走在线服务或本地翻译模型（下载 1.4–15.8 GB、按模型需 8–24 GB RAM）。安装为免安装 ZIP，需 WebView2 Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字指令驱动：简单指令本地解析，复杂指令交由 Agent 模型逐步执行并需确认
- 检测/OCR/文字抹除/排版/语音识别全部本地离线运行，无需 NVIDIA 显卡
- 多种翻译后端：Google Translate、ChatGPT 登录、API key 服务、多个本地翻译模型
- Companion 在原阅读窗口叠加翻译，Scan chapter 可整章截取导入 Studio

## 适用场景

- 把日文/韩文/中文漫画翻译成越南语、英语等八种语言
- 批量处理整章漫画的检测、抹字、翻译与排版
- 在浏览器或漫画阅读器中阅读时实时看到翻译

## 场景标签

`语音识别` `OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Say “translate page 2”, and LilyDive does it. A free, open-source Windows app that translates manga, manhwa and man
> L23: The app finds, removes and letters text on your computer and sends no picture anywhere for it. Once the models are 
> L42: **A request with anything more in it**, such as "translate every page except the cover", goes to the model connecte

## 星数曲线

```mermaid
xychart-beta
    title "lilyzono-world/lilyzono 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 29 --> 32
    line [30, 31]
```

2026-12-24 30 → 2026-12-25 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `be2d57958696` · [字段定义](../../DATASET.md)*
