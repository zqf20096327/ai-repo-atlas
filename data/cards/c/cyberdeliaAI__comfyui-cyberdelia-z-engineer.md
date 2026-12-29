# cyberdeliaAI/comfyui-cyberdelia-z-engineer

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cyberdeliaAI/comfyui-cyberdelia-z-engineer) · 组织维护

**ComfyUI 节点：用 LLM 生成与校验图像提示词**

面向 ComfyUI 的提示词工程节点包，提供文本、Conditioning、链式、Danbooru 标签与 Wildcard 五类节点：将文本或可选图片发送到 LM Studio、Ollama 或其他 OpenAI 兼容端点，生成可复用提示字符串、填充模板或经 CLIP 编码的 conditioning。Danbooru 节点内置 14 万条本地词表做标签规范化与校验；支持通配符随机/顺序抽取、preset 管理、输出清洗、错误回退与重试。需运行中的 ComfyUI 与 OpenAI 兼容端点；Conditioning 变体需 CLIP 输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个提示词节点：文本、Conditioning、Chain、Danbooru、Wildcard
- 内置 140k Danbooru 标签词表，本地校验与别名解析
- 支持 LM Studio 模型自动发现与 OpenAI 兼容端点
- passthrough 开关可绕过 LLM，保留原工作流兼容性

## 适用场景

- 为 Flux/Krea2 等模型批量生成提示词
- 把自然语言场景描述转成 Danbooru 风格标签
- 用通配符模板做 LoRA 触发词测试
- 用视觉模型把图片反向描述为提示词

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: Model-independent text, vision, wildcard, and Danbooru prompt engineering for ComfyUI. Generate a reusable prompt st
> L18: Cyberdelia Prompt Engineer sends text, or an optional image plus instructions, to LM Studio, Ollama, or another Ope
> L89: - A recent ComfyUI version

## 星数曲线

```mermaid
xychart-beta
    title "cyberdeliaAI/comfyui-cyberdelia-z-engineer 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-24", "2026-12-29"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-30 17 → 2026-12-29 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `825a812b50e9` · [字段定义](../../DATASET.md)*
