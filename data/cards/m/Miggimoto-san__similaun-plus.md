# Miggimoto-san/similaun-plus

⭐ 4 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Miggimoto-san/similaun-plus) · 个人维护

**本地离线 AI 助手：Windows 上写作、翻译与图片生成**

面向 Windows 10/11 的开源（MIT）桌面应用，围绕本地开放权重模型提供写作、翻译、图片理解与生成能力：文本用 Ollama 运行的 DeepSeek-R1（长文分段处理、译文数字日期交叉核对），图片用 Qwen3-VL 描述与 FLUX.2 klein 生成/编辑；可读取 Word/Excel/PPT/PDF 并导出多种格式，联网搜索与 Google 集成需用户授权，启动时生成新密钥并记录联网日志。安装器约 15-35 分钟，模型按配置下载 3-22 GB，作者声明为业余项目、不提供主动支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行、安装后可离线使用，联网前询问并记录日志
- DeepSeek-R1（Ollama）写作翻译，Qwen3-VL 与 FLUX.2 klein 处理图片
- 读取 Word/Excel/PPT/PDF/扫描件并导出 Word/PDF/HTML/PPT
- 系统监控面板显示 CPU/GPU/内存/温度并可设负载上限

## 适用场景

- 无网络环境下进行文本写作与翻译
- 本地生成和编辑图片并生成图片描述
- 读取本地 Office/PDF 文档并转换导出格式

## 场景标签

`AI 助手` `图像生成` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L7: Similaun+ is a small Windows app around local, open-weight models. It is free, open source (MIT) and needs no accoun
> L15: - **Write and translate** with DeepSeek-R1, running in Ollama. Long texts are processed in parts; numbers and dates
> L17: - **Pictures**: describes them (Qwen3-VL), creates and edits them (FLUX.2 klein).

## 星数曲线

```mermaid
xychart-beta
    title "Miggimoto-san/similaun-plus 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e466e4bd8827` · [字段定义](../../DATASET.md)*
