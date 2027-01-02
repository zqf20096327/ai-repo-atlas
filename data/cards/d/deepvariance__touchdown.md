# deepvariance/touchdown

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/deepvariance/touchdown) · 组织维护

**终端里的开源编码代理：写代码、跑测试、修到通过**

运行在终端中的编码代理 CLI：以自然语言下达任务，代理读取项目、编写代码、每次改动后运行项目测试并在失败时回修，直到测试通过。支持在多个标签页中并行运行多个代理分别处理子任务，结果合并后统一测试。模型提供方可选且可在会话中途切换；命令在无网络沙箱中执行，推送/发布前需确认；用私有 .brain 目录记录代码结构与决策；提供消息级回退（含文件状态）。官方称 Windows 尚不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次改动后自动运行测试并迭代修复直到通过
- 多代理标签页并行处理多个子任务并合并验证
- 支持多家模型提供方，可在会话中途切换
- 沙箱无网执行 + 推送/发布前人工确认

## 适用场景

- 用一句话让代理定位并修复失败测试
- 把可拆分的任务并行分给多个代理同时做
- 用本地 Ollama 模型在终端离线跑编码任务
- 让代理为项目生成图像、视频、语音、音乐素材

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Touchdown is a coding agent that lives in your terminal. Tell it what you want in plain words. It reads your project
> L42: - **Use any model.** TensorFactory, your ChatGPT plan, OpenAI, Anthropic, Google, OpenRouter, Ollama and more. You 

## 星数曲线

```mermaid
xychart-beta
    title "deepvariance/touchdown 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-25 7 → 2027-01-02 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `74120d13e2e2` · [字段定义](../../DATASET.md)*
