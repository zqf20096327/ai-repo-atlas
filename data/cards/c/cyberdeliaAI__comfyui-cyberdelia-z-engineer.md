# cyberdeliaAI/comfyui-cyberdelia-z-engineer

⭐ 18 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/cyberdeliaAI/comfyui-cyberdelia-z-engineer) · 组织维护

**ComfyUI 节点：用 LLM 为图像工作流生成提示词**

为 ComfyUI 提供提示词工程节点集：将文本或可选图像加指令发送到 LM Studio、Ollama 或其他 OpenAI 兼容端点，输出可复用提示词字符串、填充后的模板、经校验的 Danbooru 标签或 CLIP 编码的 conditioning。含文本、conditioning、链式、Danbooru、通配符五类节点，支持通配符关闭直通、顺序提示、keep terms 与输出清洗。需较新 ComfyUI 版本与运行中的 OpenAI 兼容端点；Danbooru 词表为静态快照且含 NSFW 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类提示节点共享同一生成管线，支持 passthrough 绕过 LLM
- Danbooru 节点配 14 万标签本地词表，做别名与子短语校验
- 通配符模板支持可编辑标签、随机/顺序抽取与 prompt_seed 控制
- 图像转提示需视觉模型，支持 LM Studio 已加载模型自动发现

## 适用场景

- 为 Krea2、Flux 等工作流批量生成图像提示词
- LoRA 测试时用通配符模板批量出提示
- 将自然语言场景描述转成动画模型可用的 Danbooru 标签

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18: Cyberdelia Prompt Engineer sends text, or an optional image plus instructions, to LM Studio, Ollama, or another Ope
> L103: Via ComfyUI Manager, search for **Cyberdelia** and install the node.

## 星数曲线

```mermaid
xychart-beta
    title "cyberdeliaAI/comfyui-cyberdelia-z-engineer 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `879021245406` · [字段定义](../../DATASET.md)*
