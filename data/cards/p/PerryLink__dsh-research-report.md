# PerryLink/dsh-research-report

⭐ 225 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**给 DeepSeek Harness 加可核查研究报告的社区插件**

面向 DeepSeek Harness 的社区插件：给模型登记证据的工具，把报告中的每条 claim 绑定内容寻址（SHA-256）不可变证据快照，逐字节定位核对数字与引文并输出五态判定（verified/unverified/insufficient/disproven/contradicted），封存为含 manifest.json 的版本化自包含报告目录，另附独立 CLI dsh-research-verify 离线复核。核查为纯本地确定性计算，默认零模型调用；Node ^24.22.3 || >=26.13.1，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内容寻址证据账本：快照按 SHA-256 存储，读取时重算哈希检测篡改
- 逐 claim 五态核查并在正文显式标注 [未核实]/[已证伪] 等标记
- 封存报告含 manifest.json SHA-256 封印，可经独立 CLI 离线复核
- 确定性核查默认零额外模型调用，零遥测

## 适用场景

- 让 AI 生成的研究报告每条结论可被他人离线复核
- 对 AI 报告中的数字与引文做字节级核查
- 需要篡改留痕的证据账本管理研究证据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L35: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录包含 `report.md`
> L205: |Harness|DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-rc.1`，2026-12-24；已适配 `0.4.1-alpha.1` PTC 默认模式）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-28", "2027-01-01"]
    y-axis "stars" 221 --> 226
    line [222, 223, 224, 225]
```

2026-12-02 222 → 2027-01-01 225（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c5b05091a48b` · [字段定义](../../DATASET.md)*
