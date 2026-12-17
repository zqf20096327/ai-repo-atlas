# MoShouSecurity/Easy_Analyzer

⭐ 33 · Rust · MIT · 推送 2026-11-04 · [GitHub](https://github.com/MoShouSecurity/Easy_Analyzer) · 个人维护 · 中文 README

**应急响应人员的跨平台证据分析与案件管理工具**

Rust 编写的应急响应分析工具，提供 CLI 与桌面 GUI 两种形态。将 EVTX、Linux/SSH/Web 日志、进程快照、PCAP 抓包导入独立 .eair 案件项目，内置本地规则筛查（暴力破解、权限变更、日志清除等）与 IP/域名/URL 的离线 IOC 匹配，支持 HTML/JSON 报告导出与 Windows/Linux 排查命令速查。解析与匹配默认本地完成；AI 辅助分析需用户主动配置 OpenAI 兼容服务地址并选择证据范围后发送。不读取第一版项目格式，不支持实时抓包与 TLS 解密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 日志、进程快照与离线流量导入同一 .eair 案件项目，可跨机器续办
- 本地规则筛查与离线 IOC 匹配（IPv4/IPv6、域名、URL）
- AI 辅助分析：用户选择证据范围、发送前预览预算、支持相似日志聚合
- 导出 HTML/JSON 完整报告，附 Windows/Linux 各 24 条排查命令速查

## 适用场景

- 导入 Windows/Linux 主机日志与抓包文件做离线入侵线索筛查
- 多天持续的应急响应案件用 .eair 项目保存证据与备注
- 用自有 OpenAI 兼容服务对可疑日志做批量 AI 分析
- 为响应报告导出保留原始证据引用的 HTML/JSON 文件

## 场景标签

`网络安全` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Easy Analyzer 是使用 Rust 开发的跨平台应急响应分析工具，提供命令行 CLI 和桌面 GUI。支持 Windows x64、Linux x64、macOS ARM64，适合离线证据分析、现场排查和多天续办的应急响应
> L9: 默认在本地完成解析、规则筛查与 IOC 匹配。需要 AI 辅助时，由用户选择证据范围并主动发送到配置的 OpenAI 兼容服务。
> L23: |AI 辅助|按全部证据、当前筛选或本地可疑项分析；发送前预览范围与预算，按配置分批及跨批汇总，校验证据引用，保留有效结果和历史。|

## 星数曲线

```mermaid
xychart-beta
    title "MoShouSecurity/Easy_Analyzer 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-17"]
    y-axis "stars" 27 --> 34
    line [29, 28, 29, 31, 32, 33, 33]
```

2026-11-18 29 → 2026-12-17 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f0940c504c09` · [字段定义](../../DATASET.md)*
