# xiabai2008/ruoyi-scan

⭐ 93 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**给安全人员做若依框架专项漏洞扫描并出三态判定报告的工具**

面向若依（RuoYi）及其衍生 Java 后台框架的专项漏洞扫描器：插件化架构，84 个 POC 插件覆盖若依 5 种变体、Spring Boot、JeecgBoot、芋道 yudao；核心机制是三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常时强制 UNKNOWN 而非标 SAFE。附带 WAF 绕过、漏洞利用链、7 种格式报告、Web API、nuclei 模板兼容执行。AI 能力（自然语言生成 POC、结果分流、报告解读）默认关闭、需 --ai-setup 启用，可配本地 Ollama 或多家 API 厂商。能力声明基于自建仿真靶场的 GT 实测，README 明确标注未经大规模实战检验、单人维护。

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

- 三态判定（CONFIRMED/SAFE/UNKNOWN），异常强制 UNKNOWN 不冒充 SAFE
- 84 个 POC 插件 + 若依 5 变体识别与逐版本 POC 过滤
- 兼容执行 nuclei-templates YAML（http 协议子集）
- 桌面端单 exe 双击即用，引擎编译期内嵌

## 适用场景

- 对政企/外包中的若依二开项目做未授权访问、RCE、SQL 注入等专项排查
- 先扫广度后用本工具对疑似若依目标做深度确认与合规报告交付
- CI/CD 中以 SARIF 输出集成安全扫描门禁
- 用配套开源仿真靶场复现并复核扫描器判定指标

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
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 74 --> 94
    line [75, 77, 78, 80, 81, 82, 83, 84, 86, 87, 90, 91, 92, 93, 93]
```

2026-12-04 75 → 2027-01-02 93（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3be4572c9f04` · [字段定义](../../DATASET.md)*
