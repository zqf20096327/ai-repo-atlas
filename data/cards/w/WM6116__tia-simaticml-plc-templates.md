# WM6116/tia-simaticml-plc-templates

⭐ 4 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/WM6116/tia-simaticml-plc-templates) · 个人维护 · 中文 README

**AI 生成西门子 TIA Portal 梯形图与 HMI 的模板与工作流仓库**

面向 PLC/HMI 工程开发的模板与工具集：通过复制提示词给 AI Agent（豆包、DeepSeek Harness、WorkBuddy 等），按仓库内 AGENTS.md 与文档工作流生成 SimaticML FlgNet/v2 梯形图、SCL 块、WinCC 变量表与画面 XML、SFC 图，并经离线校验器检测地址冲突后导入 TIA Portal V15+。提供 7 套标准工程模板，核心 XML 生成零第三方依赖，导入需 Windows 上的 TIA Portal 与 .NET Framework 编译的 Openness CLI。最终结果以 TIA Portal 实际编译为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供可直接复制给 AI Agent 的完整 PLC 生成提示词与工作流文档
- 纯 Python 生成 SimaticML 梯形图/SCL/WinCC XML/SFC，核心零第三方依赖
- 离线校验器检测地址重叠、未声明符号与 HMI 悬空变量绑定
- 7 套标准工程模板（交通灯、洗衣机、搅拌机等）
- Openness CLI 批处理导入 TIA Portal 并执行编译校验

## 适用场景

- 让 AI 助手按仓库规则自动生成整套 PLC 梯形图与 HMI 程序
- 不用安装博图，先离线生成并校验 XML 产物
- 以模板仓库方式新建工业控制项目并快速改造
- 将生成产物批处理导入 TIA Portal 工程并编译验证

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **复制给你的 Agent（豆包、DeepSeek Harness、WorkBuddy 等）即可获取 PLC 生成工作流：自动生成西门子博图 TIA Portal 梯形图、HMI 画面、变量表与标准工程模板。**
> L40: 无需在开发机或云端 CI 安装庞大的 TIA Portal，即可通过纯 Python 代码生成符合西门子 Openness 规范的 **SimaticML `FlgNet/v2` 梯形图（`OB` / `FC` / 系统实例 `D

## 星数曲线

```mermaid
xychart-beta
    title "WM6116/tia-simaticml-plc-templates 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `af5e1b356436` · [字段定义](../../DATASET.md)*
