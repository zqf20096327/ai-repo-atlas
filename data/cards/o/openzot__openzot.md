# openzot/openzot

⭐ 32 · Go · MIT · 推送 2026-11-20 · [GitHub](https://github.com/openzot/openzot) · [官网](https://zot.im) · 个人维护

**无人值守的自动化软件工厂：接工单自动写码测试修复**

zot 是单二进制（约 11 MiB）的自动化编码 agent：读取包含目标、验收标准和约束的工作订单（YAML 文件），自行规划、编辑、构建、测试并修复直至完成，无需逐条确认编辑的对话循环。支持无人值守运行机制：上下文压缩、循环检测、可恢复日志、watch 模式监听订单文件夹。直接对接任意 OpenAI 兼容模型供应商，自带密钥，无遥测。支持 Linux/macOS（amd64/arm64），附容器镜像与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工单驱动：YAML 订单含目标、验收标准与约束，支持队列/批量/流式
- 单 ~11 MiB 二进制，直接对接任意 OpenAI 兼容 provider，无遥测
- 无人值守机制：压缩、循环检测、可恢复日志、--watch 订单投递箱
- 公开运行的 factory 实例，每 30 分钟按常驻订单交付

## 适用场景

- 下达明确验收标准的编码任务让 agent 自主完成
- 挂机持续运行常驻订单自动交付产出
- 本地 ollama 或自建网关接入自定义模型端点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: zot is an automated software factory in a single ~11 MiB binary. It takes a
> L42: the folder into a drop box. Any OpenAI-compatible provider works -
> L50: - **Built to run unattended.** Compaction, loop detection, resumable logs. → how it works

## 星数曲线

```mermaid
xychart-beta
    title "openzot/openzot 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-12-05", "2026-12-08"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-08 29 → 2026-12-08 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `63e6686e32c1` · [字段定义](../../DATASET.md)*
