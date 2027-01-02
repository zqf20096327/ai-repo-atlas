# Alaa-Eldeen-Essam/hibr

⭐ 5 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Alaa-Eldeen-Essam/hibr) · [官网](https://alaa-eldeen-essam.github.io/hibr/) · 个人维护

**本地拉取、运行并对比 25+ OCR 引擎的多语言 OCR 工具**

以类 Ollama 的模型拉取方式管理 OCR 引擎：通过 `hibr pull` 下载 17 个本地引擎（Tesseract、PaddleOCR、EasyOCR、Surya、GLM-OCR、DeepSeek-OCR 及任意 GGUF 视觉模型）与 8 个云引擎（Gemini、Claude、OpenAI 等），统一由 CLI、REST API、Python 库和 Tauri 桌面应用调用。输出行框、表格、阅读顺序与可搜索 PDF，支持同页对比多引擎并按速度排序。每个引擎运行在独立 Python 环境的 engine pack 中，互不干扰。项目处于 early preview，作者声明接口可能破坏性变更，Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一接口接入 17 个本地离线引擎与 8 个云引擎
- 桌面应用支持行级修正、局部重读与可搜索 PDF 导出
- 同页并排对比多引擎结果与速度，含七种文字基准
- 每个引擎独立 Python 环境与 worker 进程隔离

## 适用场景

- 在本地离线批量识别多语言扫描件和发票
- 对比多个 OCR 引擎在同一文档上的效果
- 搭建本地 OCR REST API 供其他程序调用

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L17: **Hibr is like Ollama, but for OCR**:¹ pull an OCR model, run it on your own computer, offline, and compare it with
> L21: OCR.space), through the same command line, REST API, Python library and desktop app.
> L31:  ¹ Hibr is an independent project and is not affiliated with or endorsed by Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "Alaa-Eldeen-Essam/hibr 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-21 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4b5282dea18e` · [字段定义](../../DATASET.md)*
