# Omnezis-labs/OMNIREASON-GitHub

⭐ 3 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Omnezis-labs/OMNIREASON-GitHub) · 组织维护

**为 DeepSeek Harness 提供本地化推理工具：故障诊断、证据核验与受限代码合成**

以 DeepSeek Harness 插件形式分发的本地推理工具包，提供三类能力：故障隔离（在多个测试失败时找出候选原因并选择区分性测试）、TAP 13 报告对比（识别新增通过与回归）、以及两种预定义优化格式的 JavaScript 受限合成。插件默认关闭，无 Harness 之外的运行时依赖，不做直接 API 调用，不执行生成的源码；提供 /omni 命令族的分档预算模式、离线 demo.html 与 Windows 安装流程（含 SHA256 校验）。README 标注为实验性 beta，仅在 Windows Desktop 0.2.2-rc.5 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 故障隔离：给出候选解释并选择能区分原因的测试
- 对比扁平 TAP 13 报告，识别新增通过与回归
- 受限合成：评分与有效性规则分离的优化任务 JS 生成
- 离线 demo.html 无需服务器、API key 或安装即可运行诊断

## 适用场景

- 多个测试同时失败时定位可能的故障组件
- 回归审查：对比修复前后的测试报告
- 在预定义优化格式下生成可供审查的 JavaScript 求解器

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: OMNIREASON — local reasoning tools for DeepSeek Harness
> L16: When two tests fail, which check would distinguish the possible causes? OMNIREASON can answer that question locally
> L25: > **Experimental beta:** this is a specialized local reasoning toolkit, not a replacement model or evidence of flag

## 星数曲线

```mermaid
xychart-beta
    title "Omnezis-labs/OMNIREASON-GitHub 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `2595b241f43f` · [字段定义](../../DATASET.md)*
