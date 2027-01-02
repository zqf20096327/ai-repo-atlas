# renezander030/blender-cli

⭐ 16 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/renezander030/blender-cli) · 个人维护

**供 AI agent 驱动 Blender 的零依赖 CLI：跑 bpy 出 JSON**

单文件、零依赖的命令行工具，把本地 Blender 安装变成 agent 可驱动的确定性接口：以 `blender --background` 无头运行 agent 编写的 bpy Python 代码，从 Blender 的 stdout 中提取干净的 JSON 结果返回。覆盖场景搭建、建模、关键帧动画、渲染与资产导出，无需 MCP 服务器、HTTP 守护进程、插件或 API key。要求本机 Blender 3.0+（在 4.3 与 5.2 LTS 上测试），提供 safe mode 导入白名单、代码 SHA-256 审批绑定、变更摘要、渲染/导出 SHA-256 校验等机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无头运行 agent 编写的 bpy Python，输入输出均为 JSON
- safe mode 静态+运行时双重检查导入白名单，--unsafe 放开
- exec --check 报告 code_sha256，--expect-sha256 保证审批与执行代码一致
- 渲染与导出返回 SHA-256 与容器/编解码信息作为产物凭证

## 适用场景

- 让 AI agent 无头搭建场景、建模并渲染出图作为验证
- 批处理渲染/导出 3D 资产并用 manifest --resume 断点续跑
- 对 .blend 文件做对象级 diff 与验收检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: blender-cli: Blender, driven by your agent. JSON in, bpy runs headless, JSON out.
> L9: **Your agent writes the `bpy`. This runs it.** `blender-cli` is a zero-dependency, single-file CLI that turns a loca
> L5:  Blender 3.0+, tested on 4.3 and 5.2 LTS

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/blender-cli 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 17
    line [10, 11, 13, 15, 16, 16]
```

2026-12-17 10 → 2027-01-02 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `654dad133d51` · [字段定义](../../DATASET.md)*
