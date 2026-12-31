# PerryLink/dsh-research-report

⭐ 224 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**DeepSeek Harness 插件：生成可离线逐条复核证据的封存研究报告**

面向 DeepSeek Harness 的社区插件，给模型一个主题与来源后，将每条结论绑定到内容寻址的 SHA-256 证据快照，按字节级字面定位核对数字与引文并输出五态判定，最终封存为含 manifest.json、审计日志与证据原文的版本化报告目录；持有者可用独立 CLI dsh-research-verify 离线重算复核。核查与封存为纯本地确定性计算，默认零模型调用；核查为字节级而非语义级，转述结论会判 unverified。通过 dsh plugin 命令安装，支持 npm 与 git 渠道。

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

- 内容寻址证据账本：快照按 SHA-256 存储，读取时重算哈希，篡改即判 contradicted
- 逐条 claim 五态核查（verified/unverified/insufficient/disproven/contradicted）并在正文标注
- 封存为自包含版本化报告目录，封印为 manifest.json 的 SHA-256，支持可选 Ed25519 签名
- 独立 CLI dsh-research-verify 支持离线复核，输出 json/sarif 格式

## 适用场景

- 让 agent 产出研究报告时每条数字与引文都有可复核的证据快照
- 拿到报告目录后在自己机器上离线核验结论是否与来源一致
- 需要防篡改审计留痕的调研与尽调流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L76: |挂载组件|4 个工具（`evidence_add`、`research_report`、`ledger_query`、`research_trail`）、`ctx.researchReport` 服务、`dsh-research
> L205: |Harness|DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-rc.1`，2026-12-24）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-28", "2026-12-31"]
    y-axis "stars" 221 --> 225
    line [222, 223, 224, 224]
```

2026-12-01 222 → 2026-12-31 224（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ca6520092967` · [字段定义](../../DATASET.md)*
