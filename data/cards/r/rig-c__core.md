# rig-c/core

⭐ 31 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/rig-c/core) · [官网](https://rig-c.org) · 组织维护

**让 AI agent 编写并自校验 2D 骨骼绑定的 rig 编译器**

rigc 是 rig-c 工具链中的编译器：输入零件 PNG、rig spec 与 motion spec，输出 Spine 4.3 格式的 skeleton.json 与 skeleton.atlas，可加载进任何 Spine 运行时并导入 Spine 编辑器。写入前运行一组具名断言（共 51 条），全部通过才落盘，失败以规则命名且不产生文件。包内自带校验器，仓库 CI 用 spine-core 往返解析对齐断言判定。以 npm 包分发并作为 agent skill 提供，配套 build/render/inspect/preview/vote 等子命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译产出 Spine 4.3 skeleton.json/atlas，可导入 Spine 编辑器
- 51 条具名断言门控，未全绿不写任何字节
- 提供 render/inspect/preview/vote 等子命令与深度驱动绑定、alpha 派生裁剪
- 以 npm 包分发并作为 agent skill 提供

## 适用场景

- 让 AI agent 编写骨骼绑定并自行校验产出
- 把零件 PNG 编译成可导入 Spine 编辑器的骨骼动画
- 在 CI 中对生成的 rig 规格做往返校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: repository's CI. Built so AI agents can author rigs and check their own work; it ships
> L15: as an agent skill. Its canonical npm package is `@rig-c/core`, under the toolchain's
> L19: rigc is the compiler in the rig-c toolchain. `@rig-c/parts`

## 星数曲线

```mermaid
xychart-beta
    title "rig-c/core 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-07", "2026-12-09"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 28, 29, 30, 31, 31]
```

2026-11-10 24 → 2026-12-09 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `24daaacfb2dd` · [字段定义](../../DATASET.md)*
