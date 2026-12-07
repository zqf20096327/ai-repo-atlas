# lingdongbudong/Comfyui-Anima-Wardrobe-V4

⭐ 63 · Python · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/lingdongbudong/Comfyui-Anima-Wardrobe-V4) · 个人维护 · 中文 README

**给 ComfyUI 用户的动画风格提示词随机生成插件，按五级 NSFW 档位分控**

ComfyUI 自定义节点集，包含提示词随机生成、分级审查、拼接与检查修复四个节点；从角色库（2383 位女性角色、288 个作品）与场景库（261 条）按档位闸门随机组合英文标签串，输出 STRING 直接连入 ComfyUI 工作流，不生成图片。核心机制是五级 NSFW 档位（判定表+段下限+逐选项上抬+人工下调）、三层权重（段/字段/选项）、seed 可复现。零第三方依赖，纯 Python + 原生 JS，节点文件放入 custom_nodes 重启即用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级 NSFW 档位闸门：候选池先按档位收敛再抽取，低档不越界
- 角色库 2383 位女性角色（288 个 IP）+ 场景搭配 261 条，带角色浏览器与随机池
- 三层权重（段/字段/选项，0=关闭，3.0=必现），seed 固定时逐字节可复现
- 零第三方依赖，插件放入 custom_nodes 即可运行

## 适用场景

- 在 ComfyUI 里批量生成带角色/场景的提示词而不手写标签
- 按档位严格控制系统输出内容的露骨程度
- 固定 seed 复现某次提示词结果，或每次运行自动换角色

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L26: > ANIMA3 提示词随机生成插件 —— 按五级 NSFW 档位随机组合一段完整正文，
> L53: 接上去之后六条底模流自动全部吃到，工作流**一根线都不用改**；拔掉线就回到手写文本框。
> L69: |`AnimaV4RandomPrompt` **Anima 提示词随机生成（V4）**|AnimaWardrobeV3|`nsfw_level` 档位 `seed` -1=每次重抽 `tag_cap` 标签数上限 `base_p

## 星数曲线

```mermaid
xychart-beta
    title "lingdongbudong/Comfyui-Anima-Wardrobe-V4 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 44 --> 64
    line [45, 51, 53, 55, 56, 57, 59, 60, 61, 63, 63]
```

2026-11-02 45 → 2026-12-07 63（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7cfe537b8b54` · [字段定义](../../DATASET.md)*
