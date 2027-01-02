# mandarwagh9/backbone

⭐ 4 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/mandarwagh9/backbone) · 个人维护

**按本机内存挑选、下载并本地运行文本/视觉/图像模型**

Backbone 用 Rust 编写，读取本机内存与显卡信息计算可容纳的模型，从自带十模型目录中选择文本、读图与生图三个模型，下载后在本地运行 llama.cpp 类引擎。用户经浏览器页面、CLI 或 OpenAI/Anthropic 兼容 API 使用。提供模型卸载/加载调度、下载断点续传、checksum 校验与 folder agent 等示例。README 声明 0.2.0 为早期版本，仅在唯一一台 16 GB 内存笔记本上实际运行过，其余硬件行均为模拟配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 读取本机内存与 GPU 信息，展示模型可容纳量的计算过程
- 提供 OpenAI（/v1/chat/completions、/v1/responses、/v1/images/generations）与 Anthropic（/v1/messages）兼容端点
- 经 Vulkan/CUDA/Metal 在本地运行模型，Linux 下无独显也能在 CPU 运行
- 内含 folder agent 示例：只读文件夹中的 PDF/Word/Excel 等文档并回答问题

## 适用场景

- 在显存/内存有限的本机上挑选能跑得动的本地模型并直接使用
- 为 OpenAI/Anthropic 客户端或 Claude Code、Codex 等编码 agent 提供本地模型端点
- 用 CLI 对本地文件做问答或生成图像

## 场景标签

`图像生成` `推理引擎` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L3: Backbone looks at your computer and works out which AI models fit its memory: one that writes text, one that reads p
> L99: - llama.cpp, if you want every setting in your own hands. Backbone runs its server and sets the options for you.

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/backbone 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7ef2538d7710` · [字段定义](../../DATASET.md)*
