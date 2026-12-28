# galfrevn/typ0

⭐ 54 · C · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/galfrevn/typ0) · [官网](https://typ0.sh) · 个人维护

**面向开发者的 300 KB 级终端编码 agent**

typ0 是以单一小体积可执行文件分发的终端编码 agent，支持并行运行多个 agent 修复同一失败测试并取首个通过补丁（race --prove 用退出码验证）、子代理委派、/diff //undo 暂存区回滚、分级审批模式与 macOS/Linux 沙箱写路径限制。通过 /connect 接入多家云端与本地模型，支持 ACP 编辑器集成与 MCP 外部工具。标注为 experimental，要求在版本控制下使用；Linux 需 glibc 与 libcurl，v0.2.1 尚不含 --prove/--replay。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- race 并行修复：多个 agent 各自项目副本中产出补丁，以测试退出码验证
- 沙箱模式限制写入项目、临时目录与构建缓存，并保护 ~/.ssh 等敏感路径
- 脚本/CI 可用 ask --json 与 --max-cost/--max-steps/--max-time 控制运行
- 自带与 Codex、Claude Code、OpenCode 等的启动时间与内存基准数据

## 适用场景

- 在终端里对失败测试并行尝试多种修复并审阅补丁
- 把修复流程接入 CI 脚本并限制成本与步数
- 通过 MCP/ACP 把 agent 接入编辑器与外部工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An open-source terminal coding agent under 300 KB.
> L4:  Try several fixes in parallel and review the first patch that passes your tests.

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/typ0 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 45 --> 55
    line [46, 51, 54]
```

2026-12-26 46 → 2026-12-28 54（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `79d1446ddc6c` · [字段定义](../../DATASET.md)*
