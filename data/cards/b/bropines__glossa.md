# bropines/glossa

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bropines/glossa) · [官网](https://github.com/bropines/glossa/releases) · 个人维护

**划词即译的桌面翻译工具，支持 OCR、词典与 AI 翻译接口**

以 Rust 编写的跨平台（Windows/macOS/Linux）桌面翻译器：任意程序中选中文本按热键即可在光标旁弹出翻译，支持屏幕区域 OCR 识别与翻译、在线/离线词典（StarDict/DSL/XDXF/TSV）、文本朗读。内置免密钥翻译服务（Google、Microsoft、Yandex、DeepL 等），可配置任意数量的 OpenAI 兼容 AI 翻译端点；通过 JavaScript/Python/Java 等模块协议扩展，兼容 QTranslate 服务与 pot-app 插件。自述为 QTranslate 的 clean-room 继任者。0.1.0 首个稳定版，下载文件未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 全局划词热键翻译与鼠标模式，popup 显示于光标旁
- Google Lens 内置 OCR，离线回退到 Windows OCR/Apple Vision/Tesseract
- 任意 OpenAI 兼容端点作 AI 翻译器，流式输出，支持本地 Ollama/LM Studio
- 多语言模块协议，兼容 QTranslate 服务与 pot-app 插件

## 适用场景

- 阅读外文资料时划词即时翻译
- 识别屏幕区域内的文字并翻译
- 接入自有 OpenAI 兼容接口做翻译
- 从 QTranslate 迁移服务、主题与设置

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3:  A fast, small, extensible desktop translator.
> L147: - **AI translators**: any number of OpenAI-compatible endpoints (OpenAI,
> L161: - Google Lens is built in and needs nothing installed. Offline: Windows OCR

## 星数曲线

```mermaid
xychart-beta
    title "bropines/glossa 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 3 --> 20
    line [4, 5, 6, 8, 10, 12, 13, 15, 16, 17, 18, 19, 19]
```

2026-11-26 4 → 2026-12-25 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ed998e486a96` · [字段定义](../../DATASET.md)*
