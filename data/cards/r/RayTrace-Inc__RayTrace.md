# RayTrace-Inc/RayTrace

⭐ 149 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/RayTrace-Inc/RayTrace) · [官网](https://www.raytracer.si/) · 组织维护

**为编码 agent 提供本地沙箱隔离与行为审计记录的工具**

RayTrace 将 Claude Code 或 Codex 运行在隔离沙箱中——Docker 容器套 gVisor，再置于 Lima 创建的 Linux VM 内——由沙箱外的采集器记录每条命令的真实退出码、文件读写与网络连接，agent 无法关闭或篡改记录。仪表盘分两层呈现：agent 报告的 Tool calls 与机器记录的 Sandbox evidence，可导出文件差异为补丁，支持从任意步骤分叉重跑并对比结果。本地沙箱免费且 MIT 许可、不上传数据；云端沙箱为可选。链路概率归因等部分功能需自行配置模型 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱外采集器记录命令、退出码、文件变更与网络连接，agent 无法关闭
- Tool calls 与 Sandbox evidence 双层对照仪表盘，支持导出补丁
- Playground 从任意步骤分叉重跑，可换模型/消息/文件并按检查命令评分
- Initial scan 按风险 1-5 级评估文件并可限制 agent 修改

## 适用场景

- 核验编码 agent 是否真的只做了它声称的操作
- 在不信任 agent 权限的前提下安全运行自动编码任务
- 对比不同模型或提示在相同步骤下的运行结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L53: RayTrace runs Claude Code or Codex in that isolated copy, records what actually
> L56: Each local sandbox is a Docker container under gVisor,
> L58: machine's files or private networks. A collector outside the sandbox — which

## 星数曲线

```mermaid
xychart-beta
    title "RayTrace-Inc/RayTrace 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 144 --> 150
    line [145, 149]
```

2026-12-04 145 → 2026-12-05 149（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `67898e6946d0` · [字段定义](../../DATASET.md)*
