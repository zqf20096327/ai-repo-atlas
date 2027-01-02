# brennocm/pwncortex

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/brennocm/pwncortex) · 个人维护

**面向独立渗透测试者的自托管测试编排与报告平台**

以「资产→发现→证据→报告」流程组织的自托管渗透测试平台：导入 Nmap/Nessus/Nuclei/Burp 等扫描结果进入分诊队列，人工接受后生成带 CVSS 评分、CWE/CVE、截图证据的 finding，最终经 Jinja 沙箱模板由 WeasyPrint 渲染为 PDF 报告。附 25 个葡语 finding 模板、125 项检查清单、NVD/KEV/EPSS 富集。AI 助手以侧边栏形式基于本地 Ollama 或 OpenRouter 协助撰写 finding、翻译与执行摘要，建议需人工应用才保存。Docker 部署，支持离线模式，接口与模板为葡语（pt-BR）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式扫描器结果导入与幂等、可撤销的导入队列
- CVSS 3.1/4.0 分段编辑与服务端重算评分
- 沙箱 Jinja 模板经 WeasyPrint 生成 PDF 报告并保留版本
- AI 助手基于本地 Ollama 或 OpenRouter，支持离线模式

## 适用场景

- 独立渗透测试者管理资产、finding 并生成客户报告
- 将多种扫描器输出统一分诊合并为 finding
- 离线环境下完成测试记录与 AI 辅助撰写

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: PwnCortex organizes an engagement around the actual pentest workflow: **assets → findings → evidence → report**.
> L42: - **AI assistant**: local Ollama or OpenRouter, in a side drawer opened with `Ctrl+J` that takes the open finding o
> L80: Requirements: Docker with the Compose plugin.

## 星数曲线

```mermaid
xychart-beta
    title "brennocm/pwncortex 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-25", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1c79fc7991f0` · [字段定义](../../DATASET.md)*
