# ChanMeng666/archlang

⭐ 286 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 编译器：AI 写代码，编译器生成精确图纸**

ArchLang 是 MIT 开源的户型图领域专用语言，把 .arch 源文件编译为 SVG/DXF/PDF/PNG 图纸，带 lint 与几何校验（房间面积计算、可达性检查，错误附代码与修复建议），同一文本产出逐字节相同的图纸，impact 命令可显示修改影响范围。定位为 LLM 可写：提供编码 agent 安装技能的 npx 命令、本地与托管 MCP 服务器、ChatGPT 应用与 VS Code 扩展。限制：仅平面图，无 BIM/IFC，不支持许可图纸与图像读取，3D 预览由独立 archlang-3d 包生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .arch 文本编译为 SVG/DXF/PDF/PNG 尺寸标注图纸
- 面积与可达性为计算结果，附错误码与修复信息
- impact --lock 验证修改未影响其余部分
- 提供 MCP 服务器、agent 技能与 ChatGPT/claude.ai 接入路径

## 适用场景

- 用自然语言简报让编码 agent 生成户型平面图
- 改一个数字后验证图纸其余部分未变动
- 浏览器内试用 playground 修改示例户型

## 场景标签

 · 领域:建筑设计/ diagrams-as-code

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L63: ## For your agent
> L83:  ArchCanvas is a hosted app built on ArchLang. Maintained by Chan Meng, a single maintainer; written with AI coding

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 312
    line [26, 24, 33, 34, 35, 36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286]
```

2026-11-02 26 → 2026-12-05 286（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3e25c2f577a5` · [字段定义](../../DATASET.md)*
