# yoyohfhf2020-png/dada-ime

⭐ 3 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yoyohfhf2020-png/dada-ime) · [官网](https://github.com/yoyohfhf2020-png/dada-ime/releases/latest) · 个人维护 · 中文 README

**给 Windows 用户的带可选 AI 翻译的 Rime 拼音输入法**

基于 Rime / Weasel 源码编译的 Windows 中文输入法，内置万象拼音 Lite v18.4.0 词表，提供拼音输入、7 万余英文拼写直选、离线简繁转换与翻译面板。AI 翻译默认关闭，需自行配置云端 API（DeepSeek、通义千问、OpenAI 等 OpenAI 兼容服务）或通过 Ollama 连接本机模型；面板先查离线词典，未命中才提交翻译。提供剪贴板快捷翻译，单次最多 2,000 字符。需 Windows 10/11 x64 与 .NET Framework 4.8，程序未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Rime/Weasel 编译，内置万象拼音 Lite 七张中文词表与英文词表
- 拼音候选按 Ctrl+Y 译成英文，中英互译与反向查词
- 离线简繁转换（优先 OpenCC），打字与离线查词无需联网
- 支持云端 API 与本机 Ollama（127.0.0.1 OpenAI 兼容接口）两种翻译通道

## 适用场景

- 打字时把中文候选直接译成英文上屏
- 离线在简体与繁体之间转换输入
- 用剪贴板快捷键翻译复制的段落
- 通过 Ollama 在本机运行模型完成翻译

## 场景标签

 · 领域:桌面工具/输入法

## 证据(README 行号)

> L22: 达达的键盘组件从 Rime / Weasel 源码编译，内置 万象拼音 Lite v18.4.0 的七张中文词表和英文词表（amzxyz 等贡献者，CC BY 4.0）。安装、打字、离线查词和简繁转换无需联网。第三方许可与对应源码
> L26: **用自己的 API 翻译长句或拼音候选。** 右键 **DA** 打开主面板，点 **翻译与快捷键 → 配置 API**。支持 DeepSeek、通义千问、智谱 GLM、豆包、硅基流动、OpenAI、Google Gemini、
> L69: **首次使用**，在「翻译与快捷键」点「安装 Ollama」，从 Ollama 官网安装并启动。回到达达点「下载 Qwen 1.5B」，确认通过 Ollama 获取 qwen2.5:1.5b（约 1 GB）。下载完成后选中模型，点

## 星数曲线

```mermaid
xychart-beta
    title "yoyohfhf2020-png/dada-ime 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7db7eded465b` · [字段定义](../../DATASET.md)*
