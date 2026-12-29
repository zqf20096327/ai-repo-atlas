# andreaaaaaaaaa11111/ZeroDRAM

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/andreaaaaaaaaa11111/ZeroDRAM) · [官网](https://huggingface.co/dgjy) · 个人维护

**低内存设备本地运行大语言模型的推理引擎与应用**

以低内存运行为核心的本地 LLM 推理程序：提供 macOS 应用与小于 5 MB 的无依赖 C++ 程序，通过权重打包解码、专家按需从磁盘读取、1-4 比特分块量化等机制，将 Qwen4 35B、DeepSeek V4 Flash、gpt-oss 20B 等模型压缩后在 1-8 GB 内存限制下运行。带聊天界面，支持投放 PDF/Office/压缩包等文件并由 macOS 文本识别或 Linux Tesseract 抽取文本后问答，可选联网检索，支持自推测加速、长对话自动摘要与温控限速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重打包原位解码，无解包副本；专家权重可留在磁盘按需读取
- 内存限制只影响速度不影响输出，提供各内存档位的实测速度表
- 长对话自动摘要压缩（Qwen4 支持 262,144 tokens），Apple 芯片神经网络引擎读取长文本
- 支持 PDF/扫描/Office 文件投放问答及可选 DuckDuckGo/Wikipedia 联网检索

## 适用场景

- 在没有独立显卡、内存有限的电脑上本地运行大模型
- 离线环境对本地文档（PDF/Office/扫描件）提问
-  MacBook 上控制芯片温度进行长时间推理

## 场景标签

`聊天机器人` `推理引擎` `模型量化` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L17: is less than 5 MB of C++ without dependencies.
> L45: git clone https://github.com/andreaaaaaaaaa11111/ZeroDRAM && cd ZeroDRAM && ./build.sh
> L180: * **Weights may stay on the disk.** A large model asks a few of its many experts for every token. These are read w

## 星数曲线

```mermaid
xychart-beta
    title "andreaaaaaaaaa11111/ZeroDRAM 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `23ecc0f969b7` · [字段定义](../../DATASET.md)*
