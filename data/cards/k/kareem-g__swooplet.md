# kareem-g/swooplet

⭐ 15 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/kareem-g/swooplet) · [官网](https://huggingface.co/kareemgameel/Swooplet-Omni-2B) · 个人维护

**本地运行的语音/文字桌面控制助手：说话即操作电脑**

一个在用户自己电脑上离线运行的桌面控制应用：通过弹出面板说或输入指令，模型读取屏幕上的按钮、字段与窗口列表（必要时截图），生成短指令（click/type/scroll/draw 等）执行点击、输入、滚动、窗口管理与屏幕绘图。自带 2.2B 参数模型（1.4 GB），语音识别用 Earlybird-29M。支持打断、分步执行长任务、删除/发送前先询问、后台模式与可选联网搜索。提供 Mac dmg 与 Linux deb 安装包，Windows 暂只能以模型形式用在自己程序里。代码为 PolyForm Noncommercial 许可，禁止未经许可的商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一本地模型完成看屏、听音、点击、输入、绘图，离线运行
- 边说边执行：语句未说完即开始动作，支持中途改口与停止
- 简单指令不走模型（0.1 秒内），从屏幕控件列表直接选取
- 设置中可指向任意模型文件或接入 OpenAI 格式的其他 provider

## 适用场景

- 用语音打开应用、输入文字、操作快捷键
- 用自然语言让电脑完成多步骤桌面任务
- 无网络环境下在本地执行屏幕操作指令

## 场景标签

`GUI 自动化` `语音识别` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Tell your computer what to do. Type it or say it, and Swooplet does it.
> L113: OpenAI · Anthropic · Google Gemini · OpenRouter · Ollama · LM Studio · vLLM · anything that speaks the OpenAI form


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `55e2b298d166` · [字段定义](../../DATASET.md)*
