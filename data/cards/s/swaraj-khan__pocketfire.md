# swaraj-khan/pocketfire

⭐ 10 · Swift · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/swaraj-khan/pocketfire) · [官网](https://swaraj-khan.github.io/pocketfire/) · 个人维护

**iPhone 端离线私有 AI 聊天应用：本地运行 30+ 开源模型**

基于 Apple MLX 与 mlx-swift-lm 的 iOS 聊天应用，模型推理完全在 iPhone GPU 上进行，无服务器、无账户、数据不离开设备，飞行模式下可用。内置 32 个 MLX 格式模型的精选目录，按设备内存给出 Runs well/Tight fit 标记；支持 PDF/Word/图片等附件的本地读取与 Vision OCR、Siri/快捷指令、JSON 模式、对话分支、Face ID 锁等。需自行用 Xcode 构建安装，要求 iOS 18+，推荐 8 GB 内存机型运行 3–4B 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Apple MLX 的 100% 端侧推理，无服务器、无遥测、无账户
- 32 个精选 MLX 模型目录，按设备内存预算给出适配标记
- 本地读取 PDF/Word/文本/图片附件，扫描件用 Vision 文字识别
- Siri/快捷指令接入、对话分支、JSON 结构化输出、Face ID 锁

## 适用场景

- 在手机上离线解读外文信件、合同、表单等私人文档
- 拍摄信件或收据并用视觉模型在端侧识别与解释
- 不联网环境下使用 LLM 聊天与翻译
- 在 iOS 上跑通 Qwen/Gemma/Llama 等开源模型做本地实验

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run Qwen, Gemma, Llama, Mistral and 30+ open models on your phone with Apple MLX.
> L47: |🔒 **100% on-device**|Every reply is generated on your iPhone's GPU with MLX. No servers, no telemetry, no account.
> L103: 2. **Download once.** `ModelStore` pulls only the files MLX needs (weights, config, tokenizer and chat template) s

## 星数曲线

```mermaid
xychart-beta
    title "swaraj-khan/pocketfire 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 6, 8, 9, 10, 10]
```

2026-12-18 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f705aa774335` · [字段定义](../../DATASET.md)*
