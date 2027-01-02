# pastchais/glosyn

⭐ 3 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/pastchais/glosyn) · [官网](https://github.com/pastchais/glosyn) · 个人维护 · 中文 README

**Windows 原生翻译词典工具：划词/截图 OCR 翻译，隐私优先**

用 Rust + GPUI 构建的 Windows 10/11 x64 桌面翻译与词典应用，提供单个便携式可执行文件。功能包括双击 Ctrl 划词翻译、本地 Windows Media OCR 截图识别（图像不出本机）、Ctrl+Alt+R 原位替换（含变量/格式标记校验）、离线 ECDICT 英中词典（IPA、发音、词形、Anki/Markdown 导出）、开发者命名格式转换与自定义提示词样式。LLM 端点提供 DeepSeek、Ollama、LM Studio、OpenRouter 一键预设，API key 存于 Windows 凭据管理器，支持仅本机会话模式跳过全部联网服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Windows OCR 截图识别，图像不离开本机
- 离线 ECDICT 词典与零 key 有道 Web 词典，支持 Anki TSV 导出
- 原位替换带变量/格式标记校验与受保护粘贴
- 仅本机模式跳过联网、更新与缓存写入

## 适用场景

- 划词即时翻译中英文内容
- 截图识别并翻译图片中的文字
- 开发中查询术语翻译并导出词汇表复习
- 在受限网络下用本地 Ollama 引擎翻译

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Built with Rust, GPUI and GPUI Kit — instant selection translation, local Windows OCR, concurrent engines, and offl
> L34: - **Settings & Updates**: What's New is available from Settings. Most preferences apply instantly, LLM endpoints ha

## 星数曲线

```mermaid
xychart-beta
    title "pastchais/glosyn 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5c93e993e177` · [字段定义](../../DATASET.md)*
