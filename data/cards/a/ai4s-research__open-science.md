# ai4s-research/open-science

⭐ 2,163 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ai4s-research/open-science) · [官网](https://openedscience.com/) · 组织维护 · 中文 README

**给科研人员的本地优先 AI 科研工作台桌面应用**

基于 Tauri + React 的跨平台桌面应用，将研究全流程（探索、文献综述、实验代码、分析、图表、论文写作）整合进一个可审计的会话工作流。捆绑 OpenCode 运行时作为模型无关后端，通过 agent skills（ai4s-agent 等）串联各研究阶段并产出可溯源的工件；支持 MCP 服务器、ACP 协议、SSH/Slurm/Modal 远程计算提交，以及局域网/手机浏览器远程访问。数据默认留在本地，MIT 许可，提供 macOS/Windows/Linux 桌面构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ai4s-agent 元技能串联 explore→survey→experiment→write 四阶段并各自产出工件
- 模型无关运行时：捆绑 OpenCode sidecar，providers/skills/MCP 服务器可插拔
- 工件可溯源：图表/报告链接到生成代码、输入与环境
- token 认证网关使真实桌面 UI 可从局域网或手机浏览器访问

## 适用场景

- 从一个研究方向一键跑通文献综述到论文初稿
- 在远程 Slurm/A100 机器上复现基准实验并保留溯源记录
- 用手机浏览器在途中查看完成的图表和分析报告
- 通过 AI 操作 Chrome 抓取 live web 数据生成图表与 CSV

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Local-first, model-agnostic AI research workbench for macOS, Windows & Linux.**
> L55: - **Autonomous research agents** — the bundled `ai4s-agent` chains specialist skills
> L63: - **Model-agnostic runtime** — the UI talks through `packages/sdk` to a bundled,

## 星数曲线

```mermaid
xychart-beta
    title "ai4s-research/open-science 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2090 --> 2168
    line [2096, 2097, 2100, 2103, 2104, 2105, 2109, 2116, 2118, 2124, 2128, 2136, 2138, 2140, 2142, 2143, 2147, 2150, 2152, 2157, 2162, 2162]
```

2026-11-13 2,096 → 2026-12-12 2,162（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e4335c08bccc` · [字段定义](../../DATASET.md)*
