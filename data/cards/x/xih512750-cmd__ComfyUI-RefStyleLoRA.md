# xih512750-cmd/ComfyUI-RefStyleLoRA

⭐ 28 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/xih512750-cmd/ComfyUI-RefStyleLoRA) · 个人维护 · 中文 README

**ComfyUI 画风识别与 LoRA 配方工作台插件**

以 ComfyUI 自定义节点形式运行的画风识别与提示词工作台：拖入参考图后经四步流程（放图→核对 LoRA/C 站榜单→角色词标色与替换→可选成图质检）生成画风 LoRA 配方与反推提示词。识别依赖在线视觉 API（DeepSeek/Gemini）或本机 Ollama/LM Studio，自身不加载本地视觉模型、占用 0 显存。支持多款主流 LoRA 加载器画布读写、11+ 底模防串库隔离、SHA256 同图缓存。许可自 v1.5.0 起为 PolyForm Strict，禁止商用与二次分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 步渐进工作台：参考图解析、LoRA 核对、角色词粉色标色与一键换角、成图质检
- 免装本地视觉模型，0 显存占用，仅依赖 requests
- 读写 LoraManager / Power Lora Loader / 链式原生 LoraLoader / CR LoRA Stack 等主流加载器
- 6 道 API 密钥安全防护（仓外存储、回环白名单、日志脱敏等）

## 适用场景

- 把参考图自动解析成画风 LoRA 配方并写入画布
- 从反推提示词中分离并替换角色词，保留纯画风场景描述
- 本地 LoRA 库防串底模管理与冲突体检
- 无本地视觉模型条件下用在线 API 做成图质检对比

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **纯在线高上限轻量架构 · 免装额外模型 · 0 显存占用 · ComfyUI 四步引导画风识别与提示词工作台（v2.2.1）**：采用 **4 步渐进引导大工作台（① 放参考图 → ② 核对 LoRA/C 站榜单/角色 →
> L35: - **免装任何本地视觉模型 · 0 显存占用**：仅依赖 `requests`，安装包轻量仅 **~265 KB**，支持 DeepSeek 官方、Google Gemini 官方、本机 Ollama / LM Studio 免

## 星数曲线

```mermaid
xychart-beta
    title "xih512750-cmd/ComfyUI-RefStyleLoRA 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 27
    line [10, 21, 25, 26, 26]
```

2026-12-28 10 → 2027-01-02 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0c6bb9d84111` · [字段定义](../../DATASET.md)*
