# congxiao9399/LucidShot

⭐ 3 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/congxiao9399/LucidShot) · [官网](https://congxiao9399.github.io/LucidShot/) · 个人维护 · 中文 README

**macOS/Windows 原生截图录屏工具，含离线 PII 抹除与 OCR**

用 Swift（macOS Universal）与 .NET 8 WPF（Windows）编写的原生截图与录屏工具，MIT 开源、无 Electron。功能覆盖窗口吸附截屏与矢量标注、100% 离线的 PII 自动检测抹除（API key/JWT/邮箱/电话/IP/银行卡）、自动缩放录屏与一键 GIF、离线 OCR 与表格重建为 CSV、图片翻译，以及可接入 DeepSeek/Gemini/OpenAI/OpenRouter/Ollama 的多模态视觉问答。数据全部本地存储，仅在触发 AI 对话或在线翻译时联网。macOS 14+ 与 Windows 10/11 提供安装包、便携版与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 离线 PII 自动抹除，支持正则与逐项开关
- 自动缩放录屏、剪辑变速与一键 GIF 导出
- 内置离线 OCR（Apple Vision / WinRT OCR）与表格 CSV 导出
- 多模态视觉问答支持 DeepSeek/Gemini/OpenAI/OpenRouter/本地 Ollama

## 适用场景

- 分享截图前自动抹掉密钥、邮箱等敏感信息
- 录制带自动缩放效果的操作演示 GIF/MP4
- 从截图提取文字或表格为 CSV
- 对截图进行多语言翻译或向 AI 提问

## 场景标签

`多模态` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L34: **LucidShot** is 100% free, MIT open-source, and built natively on both desktop platforms:
> L77:  8. Multimodal AI Vision Chat (<code>A</code>) Streaming Q&A with reasoning trace — DeepSeek, Gemini, OpenAI, OpenR
> L181: - Offline capture, annotation, PII auto-redact, beautify, pinning, GIF/MP4 recording, and offline OCR require **ze

## 星数曲线

```mermaid
xychart-beta
    title "congxiao9399/LucidShot 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c0f8b7eeabe0` · [字段定义](../../DATASET.md)*
