# Guettaf-hossam/SuperDiagnosticTool

⭐ 20 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Guettaf-hossam/SuperDiagnosticTool) · [官网](https://github.com/Guettaf-hossam/SuperDiagnosticTool/releases) · 个人维护

**AI 辅助的 Windows 诊断与安全修复工具**

面向 Windows 用户与系统管理员的诊断工具：用原生 Python（psutil、winreg、socket）加至多一次批量的 PowerShell 5.1 调用采集系统遥测，运行 6 条确定性本地规则诊断磁盘、内存、CPU、DNS、事件日志、待重启等问题；可选将脱敏遥测发送给 Google Gemini 获取结构化 JSON 分析。自动修复限制在预先审计的 8 个操作注册表内，LLM 不能生成任意 PowerShell 脚本；支持 --offline 完全离线模式。提供 Windows 安装包，开发者可从源码运行，需管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 条确定性离线规则可在无 API key、无网络下完成诊断
- 8 个预审计操作注册表，Gemini 不能生成或执行任意脚本
- 高危操作前验证或创建系统还原点，全部操作记录轮转审计日志
- HTML 报告转义所有动态字符串并本地清除密钥

## 适用场景

- 排查 Windows 卡顿、磁盘空间不足、DNS 失败等常见问题
- 无网络环境下离线运行系统诊断
- 需要带审计日志与还原点保护的自动化修复
- 生成含安全转义的系统诊断 HTML 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: SuperDiagnosticTool collects Windows system telemetry using native Python (`psutil`, `winreg`, `socket`) plus at mo
> L24: - **Offline Mode (`--offline`):** Run complete diagnostics with no API key or internet connection. Also supports in

## 星数曲线

```mermaid
xychart-beta
    title "Guettaf-hossam/SuperDiagnosticTool 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8d61b79162bd` · [字段定义](../../DATASET.md)*
