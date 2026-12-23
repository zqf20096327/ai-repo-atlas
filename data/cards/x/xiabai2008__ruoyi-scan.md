# xiabai2008/ruoyi-scan

⭐ 90 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**面向安全人员的若依（RuoYi）框架专项漏洞扫描器**

针对若依及其二开变体（Vue3/App/Plus/Cloud-Plus/Magic）的专项漏洞扫描器，提供指纹识别、82 个 POC 插件、组件版本检测、WAF 绕过、漏洞利用链与三态判定（CONFIRMED/SAFE/UNKNOWN）。能力声明基于自建仿真靶场与 Ground Truth 指标，并给出适用边界（自建靶场、匿名/认证视角，不外推生产环境）。AI POC 生成与报告解读为可选能力，默认关闭，支持本地 Ollama 或兼容端点，无 Key 时降级为规则模板。提供 pip、独立 exe、桌面端与 Docker 四种交付形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三态判定：CONFIRMED/SAFE/UNKNOWN，网络异常强制 UNKNOWN
- 82 个 POC 插件 + CVE/CNVD 映射 + nuclei 模板兼容执行
- 自建仿真靶场（ruoyi-lab）作为能力验证标尺，指标可复跑
- AI POC 生成与结果分流为可选功能（--ai，默认关闭）

## 适用场景

- 对若依二开项目做授权漏洞扫描与三态判定
- 生成 HTML/PDF/DOCX/SARIF 等多格式安服交付报告
- 用 ruoyi-lab 靶场复跑并核验扫描器判定指标
- 在 CI/CD 中集成扫描并按严重度阈值退出

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L262: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证|
> L263: |AI 增强（可选，默认关闭）|零配置不发起任何 AI 请求、无警告、不改变扫描/报告契约；`--ai-setup` 一键启用（本地 Ollama/兼容端点）、`--ai-status`/`--ai-doctor` 诊断；`--

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 56 --> 93
    line [59, 70, 72, 75, 77, 78, 80, 81, 82, 83, 84, 86, 87, 90, 90]
```

2026-11-24 59 → 2026-12-23 90（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bdddfa1f165b` · [字段定义](../../DATASET.md)*
