# Arienax/gxworks-agent

⭐ 132 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Arienax/gxworks-agent) · 个人维护

**给三菱PLC工程师用的MCP服务与AI工程工作台**

面向三菱PLC的工程工具包：以MCP stdio服务器接入自有模型，或使用捆绑的Web工作台处理GX Works2/3工程。提供工程对象级读写、Ladder/ST/FBD/SFC的离线解析与编辑、编译诊断、Simulator2/3仿真测试，以及CPU感知的知识检索与确定性语义检查。通过request_key机制支持断线后恢复操作状态，发布包自带Python运行时，无需系统Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP stdio服务器提供local/service/standalone三种运行模式
- 离线解析与编辑 .gxw/.gx3 工程，兼容Ladder/ST/FBD/SFC四种语言
- lint工具检查六种工控模式并报告写冲突与扫描顺序问题
- 覆盖GX Works3的21款非安全CPU，含Simulator3多步场景测试

## 适用场景

- 让AI通过MCP读写和编辑三菱PLC工程并生成梯形图
- 对已有GXW/GX3工程做离线语义检查与编译验证
- 用Simulator2/3做版本回归测试与实时监控

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: GXWorks Agent is an engineering toolkit for Mitsubishi PLCs. Connect your own model over MCP, or use the bundled Web
> L17: |`GXWorks-Agent-MCP-windows-x64.zip`|Connecting MCP clients such as Codex, Claude Desktop, or DeepSeek Harness|`gxw
> L44: Launch `GXWorks-Agent-Launcher.exe` from the Full package and select a port. Configure a model under **Settings → M

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 141
    line [39, 41, 46, 49, 50, 51, 53, 54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101, 107, 111, 112, 114, 121, 125, 132]
```

2026-11-25 39 → 2026-12-24 132（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7faa514de24c` · [字段定义](../../DATASET.md)*
