# workflow-builder/rek

⭐ 31 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/workflow-builder/rek) · 个人维护

**授权安全研究的本地 Agent 控制台：测绘、检测并收集证据**

运行在 127.0.0.1 的本地安全研究控制台：用户提供目标与授权范围，内置 agent 完成攻击面测绘、检查执行与证据收集，结果在浏览器界面分标签页展示（资源图、发现、流量、覆盖率、报告），由人工复核。附带终端扫描器与 recon playbook（子域名枚举、存活探测、Nuclei 等），支持通过 MCP 接入 Ghidra、SAST/SCA 等外部 sidecar（默认关闭）。需 Python 3.10+，另含演练用靶场应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 按授权范围自动测绘攻击面、执行检查并收集证据
- 浏览器控制台提供资源图、发现复核队列、流量与覆盖率视图
- 终端模式提供子域名枚举、存活探测与三种 recon playbook
- 支持 MCP 协议接入外部安全工具（默认关闭，带参数级范围检查）

## 适用场景

- 对已授权的目标做侦察与攻击面测绘并复核证据
- 用 playbook 一键完成从子域名到报告的完整 recon 流程
- 用自带靶场本地评估 agent 的发现能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: REK is a local console for authorized security research. You give it a target and scope, and its agents map the surf
> L23: 3. Change the run settings or model if you want to, then start.

## 星数曲线

```mermaid
xychart-beta
    title "workflow-builder/rek 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-12-26 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9a498e37ff6a` · [字段定义](../../DATASET.md)*
