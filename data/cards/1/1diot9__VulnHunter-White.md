# 1diot9/VulnHunter-White

⭐ 42 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/1diot9/VulnHunter-White) · 个人维护 · 中文 README

**给安全研究者的 LLM 白盒漏洞挖掘 Agent 平台**

导入 GitHub 仓库或源码 zip 后，经 Recon→多路径挖掘（启发式/快速扫描 Sink 回溯/历史漏洞绕过/无约束）→Reviewer 审核→可选 FOFA 互联网验证与攻击链串联的多角色流水线产出漏洞报告。验证方式分纯静态、局部 harness 沙箱与 Docker 靶场动态三种；产出支持中文报告、Advisory 与 CVE JSON 格式，含产出日历与误报统计。需自行配置兼容 OpenAI/Anthropic 协议的 LLM 接口，可选功能（沙箱镜像、Semgrep、Debug MCP）需提前构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条挖掘路径与三种审核验证方式（靶场动态/局部 harness/纯静态）
- 支持赏金/全量/自定义三种挖掘模式，审计对象涵盖 Web 应用/组件库/混合
- 漏洞产出含产出日历、中文报告/Advisory/CVE JSON，可追问报告
- 模型商池多服务商配置，每项目可设 Token 用量上限与 Human-in-the-loop 确认

## 适用场景

- 对 GitHub 开源仓库做白盒漏洞挖掘并生成 CVE/Advisory 报告
- 结合 Docker 靶场对候选漏洞做动态复现验证
- 通过 FOFA 对漏洞做互联网复现并串联攻击链
- 从公开 GHSA 筛选可审计仓库进行批量审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: 基于 LLM 的白盒漏洞挖掘 Agent。四条挖掘路径（启发式、快速扫描 Sink 回溯、历史漏洞绕过、无约束）+ Docker 靶场 / 局部 harness / 静态验证，支持互联网复现与攻击链串联。
> L13: **流水线概要**：Recon（代码地图、鉴权、历史漏洞、文件定权）完成后开始挖掘；创建时可勾选代码库（CodeGraph 源码图 + 可选 Jar Analyzer 业务 jar 图，默认关），开启后与 Recon 并列、地图 
> L143: |LLM 接口|兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages|启动后在设置页填 Base URL、API Key、模型；没有模型无法跑 Agen

## 星数曲线

```mermaid
xychart-beta
    title "1diot9/VulnHunter-White 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 30 --> 43
    line [31, 32, 33, 34, 35, 36, 37, 39, 40, 41, 42, 42]
```

2026-11-06 31 → 2026-12-06 42（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `499ba326aa2f` · [字段定义](../../DATASET.md)*
