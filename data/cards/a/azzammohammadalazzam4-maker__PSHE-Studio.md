# azzammohammadalazzam4-maker/PSHE-Studio

⭐ 7 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/PSHE-Studio) · 个人维护

**给在普通电脑上做磁盘支撑 LLM 推理实验的原型工具**

PSHE Studio 是一个实验性的磁盘支撑推理原型：直接加载器在 PyTorch meta 设备上构建 Hugging Face 模型结构，通过 mmap 按字节偏移读取 Safetensors 张量，执行后释放参数；SQLite B-tree 索引张量名与分片地址。附双语（英/阿）聊天 UI、20 秒响应冷却、RAM 断路器与子进程隔离等稳定性措施。仅 BLOOM-560M 路径经端到端验证，GGUF 文本生成依赖可选的 llama-cpp-python 上游运行时，多分片推理未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- mmap 按字节偏移流式读取 Safetensors，模块级加载后释放回 meta
- SQLite B-tree 索引张量/分片字节范围，支持 GGUF 检查与有界反量化（Q4_0 至 Q8_0 等类型）
- RAM 断路器、进程优先级下调、300 秒超时与冷却等稳定性防护
- 英/阿双语聊天 UI 与单文件标准库 HTTP 服务器

## 适用场景

- 在磁盘上索引和检查 Safetensors/GGUF 模型的张量结构
- 对 BLOOM-560M 做低内存占用的本地文本生成实验
- 测试磁盘支撑推理路径与参考实现的 logit 一致性

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L29: PSHE is an experimental, disk-backed inference prototype. Its direct loader
> L42: > Q6_K, Q8_0, and IQ4_XS. Optional GGUF text generation uses the upstream
> L153: starts when the first chat message is sent. GGUF generation is provided by

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/PSHE-Studio 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-10 7 → 2026-12-12 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1e7f55919b31` · [字段定义](../../DATASET.md)*
