# lingdongbudong/Comfyui-Anima-Wardrobe-V5

⭐ 45 · Python · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/lingdongbudong/Comfyui-Anima-Wardrobe-V5) · [官网](https://github.com/lingdongbudong/Comfyui-Anima-Wardrobe-V5) · 个人维护 · 中文 README

**ComfyUI 用户的动漫提示词随机生成插件**

把浏览器单文件工具 ANIMA 提示词生成器的资产搬进 ComfyUI 的自定义节点插件：按五级 NSFW 档位收窄候选池、随机组合英文正文提示词，带段/字段/选项三层权重与自检回滚机制，输出 STRING 并可写进 PNG 元数据。含 2390 位角色与 271 条场景搭配数据，提供 4 个节点。纯 Python 标准库实现，运行时不联网、不调用模型、只生成提示词不出图；含 NSFW 词条，声明仅限 18 岁以上使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级 NSFW 档位闸门，低档从候选池先排除
- 三层权重（段/字段/选项）与 seed 可复现输出
- 角色库 2390 位覆盖 284 个作品 IP，场景搭配 271 条
- 纯标准库零依赖、运行时零联网，附自检 report

## 适用场景

- 为 Anima 工作流批量生成角色提示词
- 复现同一 seed 下完全相同的提示词组合
- 按档位控制提示词内容的尺度边界

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18: > **ANIMA3 提示词随机生成 · ComfyUI 自定义节点**
> L20: > 纯本地、零第三方依赖、运行时零联网 —— 只生成提示词，不生成图片。
> L64: |**零依赖零联网**|纯 Python 标准库 + 原生 JS。不联网、不上传、不调大模型|

## 星数曲线

```mermaid
xychart-beta
    title "lingdongbudong/Comfyui-Anima-Wardrobe-V5 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 27 --> 46
    line [28, 30, 31, 33, 35, 36, 37, 39, 41, 43, 44, 45, 45]
```

2026-11-08 28 → 2026-12-01 45（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a3ddc777de27` · [字段定义](../../DATASET.md)*
