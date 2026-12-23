# Neon-Sparks/ComfyUI-NeonsStyleExplorer

⭐ 22 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Neon-Sparks/ComfyUI-NeonsStyleExplorer) · 个人维护

**给 ComfyUI 用户的风格目录节点：内置千余风格与预览画廊**

一个 ComfyUI 自定义节点包，核心是风格目录：每条风格是一段渲染前缀文本，可附加到提示词上；提供文本输入输出节点、CLIP 编码变体、LoRA 加载器、checkpoint 加载器与画廊截图共多类节点。支持按模型建多个命名目录、收藏/最近使用过滤、随机掷选与逐条爬遍生成预览、JSON 导入导出风格包。通过 ComfyUI Manager 或 git clone 安装，依赖 ComfyUI 自带的 Pillow 与 numpy，需 Python 3.9+，装后需重启 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 1,000+ 风格条目，版本 2 节点含 5,870 种风格与 454 个修饰符
- 每个风格可存最多 8 张生成预览，按模型分目录管理
- 随机掷选与逐条爬遍（crawl）批量填充画廊
- LoRA/模型节点按文件夹组织画廊并携带触发词与参数备注

## 适用场景

- 为不同图像模型分别维护风格预览目录
- 逐条遍历风格批量生成对比图
- 给 LoRA 和 checkpoint 挂预览画廊与触发词

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: A style catalog node for ComfyUI. A style entry is a **style prefix** and nothing
> L8: Nodes (category **Neons**):
> L46: No extra dependencies: it uses Pillow and numpy, both of which ComfyUI already

## 星数曲线

```mermaid
xychart-beta
    title "Neon-Sparks/ComfyUI-NeonsStyleExplorer 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-24 23 → 2026-12-23 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `438233b0ce28` · [字段定义](../../DATASET.md)*
