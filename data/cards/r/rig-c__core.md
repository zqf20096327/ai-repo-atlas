# rig-c/core

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/rig-c/core) · [官网](https://rig-c.org) · 组织维护

**面向 AI agent 的 2D 骨骼绑定编译器：生成 Spine 4.3 骨架数据**

rigc 是 rig-c 工具链中的编译器：输入部件 PNG、rig spec 与 motion spec，输出 Spine 4.3 格式的 skeleton.json 与 skeleton.atlas，可导入 Spine 编辑器或加载进任意 Spine 运行时。写入前用一组命名断言校验（51 条，其中 50 条可在安装 spine-core 后与官方解析器往返比对），断言不全绿则不写盘。包自身不链接 Spine 运行时，spine-core 为开发依赖。以 npm 包分发，随附 agent skill，要求 Bun >=1.4.0。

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

- 将 rig spec 与 motion spec 编译为 Spine 4.3 skeleton.json + skeleton.atlas
- 53 条命名断言门控，断言不全绿则不写任何文件
- 提供 build/pack/render/inspect/preview/pose/chainfit/vote 等子命令
- 以 agent skill 形式分发，供 AI agent 编写 rig 并自检

## 适用场景

- 让 AI agent 从部件 PNG 与规格文件生成可校验的 Spine 骨架
- 将编译结果导入 Spine 编辑器由人工继续细化动画
- 渲染已编译 rig 的 PNG 帧与接触表用于审阅

## 场景标签

 · 领域:2D 动画/游戏美术工具

## 证据(README 行号)

> L9: **AI-authored 2D rigging and animation, verified before it is written.** rigc is
> L14: repository's CI. Built so AI agents can author rigs and check their own work; it ships
> L10: a rig compiler: a rig spec and a motion spec in, skeleton data out — in the Spine 4.3

## 星数曲线

```mermaid
xychart-beta
    title "rig-c/core 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 34, 34]
```

2026-11-24 29 → 2026-12-23 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `533ff53f7d29` · [字段定义](../../DATASET.md)*
