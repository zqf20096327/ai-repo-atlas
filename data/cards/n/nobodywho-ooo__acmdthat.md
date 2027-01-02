# nobodywho-ooo/acmdthat

⭐ 5 · Rust · EUPL-1.2 · 推送 2026-11-20 · [GitHub](https://github.com/nobodywho-ooo/acmdthat) · [官网](https://github.com/nobodywho-ooo/nobodywho) · 组织维护

**本地 LLM 把自然语言转成 shell 命令的 CLI，执行前需人工批准**

Rust 编写的命令行工具：接收自然语言请求，由本地 LLM 生成对应 shell 命令，输出经 JSON schema 约束保证可解析，附带一行解释与风险评级（正则规则匹配 sudo、rm -rf 等模式），默认拒绝的批准提示通过后经 $SHELL 执行。推理通过 NobodyWho（llama.cpp）在进程内完成，无 API key、无遥测，首次下载约 5 GB 模型后可离线运行。命令可经 --print/--json 用于脚本。Windows 不支持，macOS 声明但未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 生成命令，输出语法约束为 JSON schema
- 三级风险规则（正则匹配，不询问模型意见），高危命令需输入 run
- 支持 --model 切换本地 .gguf 或 hf:// 模型，auto 按内存选型
- 提供 15 例评测套件与 just eval 模型对比流程

## 适用场景

- 不记得命令语法时用自然语言生成 shell 命令
- 希望在离线/本机环境下完成命令生成
- 脚本中用 --json 管道获取生成的命令

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: ### *"a cmd that…"* — say what you want, get the shell command.
> L35: |🏠 **Local-first**|Inference runs in-process through NobodyWho (llama.cpp). Works offline after the first model dow
> L79: You get the command, a one-line explanation, and a risk rating. Confirm and it

## 星数曲线

```mermaid
xychart-beta
    title "nobodywho-ooo/acmdthat 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-04 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `850cc80fceb6` · [字段定义](../../DATASET.md)*
