# for-real-labs/brickbuilder-ai

⭐ 44 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/for-real-labs/brickbuilder-ai) · [官网](https://brickbuilder.ai) · 组织维护

**LEGO 积木搭建 Agent：描述或给图即生成模型与搭建说明**

BrickBuilder（Pip）接收文字描述或参考图片，用 LLM 设计 LEGO 模型，经结构与零件可用性检查后输出 3D 预览、搭建说明、零件清单与可下载的 LDraw 文件，并支持继续修改。提供网站、ChatGPT 插件与本地运行三种方式；本地默认无需账号，需要 OpenAI/Anthropic 等 API key。含三个构建 Agent（Pip、Astrology 图像转 LDraw、Fable 脚本式沙箱执行），支持用户自建 Python recipe 与实测连接规则。README 给出各选项在单一湖畔照片上的一次运行成本与零件数对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文字或图片输入生成模型、说明、零件清单与 LDraw 文件
- 三个独立构建 Agent：Pip、图像转 LDraw 的 Astrology、脚本沙箱执行的 Fable
- Fable 以受限方言、独立进程、无凭证非特权账户运行模型生成的脚本
- 用户可添加公开 Python recipe 文件，经语义检索被 Agent 选用

## 适用场景

- 描述想要的模型让 Pip 生成搭建说明与零件清单
- 用一张照片让 Astrology 设计对应的 LDraw 模型
- 基于自己的零件库存构建模型
- 为社区贡献新的搭建 recipe 与连接修复规则

## 场景标签

 · 领域:创意/3D 建模工具

## 证据(README 行号)

> L5: **A LEGO® building agent.** Tell Pip what you want to build, or give it a reference image. BrickBuilder uses an LLM 
> L24: `npm install` downloads the official LDraw parts library to `~/ldraw` if needed. To use a different library folder,
> L44: Astrology is an independent image-to-LDraw agent. It designs with physical parts from the Brickwith catalog, render

## 星数曲线

```mermaid
xychart-beta
    title "for-real-labs/brickbuilder-ai 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 33 --> 46
    line [34, 36, 40, 41, 42, 44, 45, 44, 44]
```

2026-11-19 34 → 2026-12-18 44（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8f0c6816d5f9` · [字段定义](../../DATASET.md)*
