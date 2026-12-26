# xiabai2008/ruoyi-scan

⭐ 90 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**给安全人员做的若依框架专项漏洞扫描器，输出三态判定**

针对 RuoYi（若依）及其变体（Vue3/App/Plus/Cloud-Plus/Magic）与 Java 生态（Spring Boot/JeecgBoot/芋道 yudao）的漏洞扫描工具，提供指纹识别、82 个 POC 插件、组件版本 CVE 映射、WAF 绕过、漏洞利用链、7 种格式报告与 Web API。核心机制是三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常强制 UNKNOWN。能力声明基于自建仿真靶场的 GT 指标，明确标注未经大规模实战检验；单人维护。提供 pip、exe、桌面端单文件与 Docker 四种分发形态。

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

- 三态判定：CONFIRMED/SAFE/UNKNOWN，网络异常不冒充 SAFE
- 82 个 POC 插件含 CVE/CNVD 映射与逐版本实测矩阵
- AI POC 生成与 AI 增强（默认关闭，支持本地 Ollama）
- 兼容执行 nuclei-templates YAML 模板（http 子集）

## 适用场景

- 对若依二开项目做授权漏洞扫描并输出合规报告
- 用自建靶场复现 GT 指标或测试其他扫描器
- 在 CI/服务器环境批量扫描并生成 SARIF 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L256: |三态判定|CONFIRMED（确认存在）/ SAFE（确认不存在）/ UNKNOWN（无法判定）|
> L262: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证|

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 56 --> 93
    line [59, 70, 72, 75, 77, 78, 80, 81, 82, 83, 84, 86, 87, 90, 90]
```

2026-11-27 59 → 2026-12-26 90（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `50dc629e76a4` · [字段定义](../../DATASET.md)*
