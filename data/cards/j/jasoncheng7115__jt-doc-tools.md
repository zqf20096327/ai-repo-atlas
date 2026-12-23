# jasoncheng7115/jt-doc-tools

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架式 PDF/Office 文件处理平台，55 个工具供企业与内网使用**

自架、开源的整合式 PDF/Office 文件处理平台，55 个工具覆盖表单填写、用印、浮水印、合并拆分、OCR、去识别化、格式转换、差异比对、逐句翻译、电子发票处理等。企业功能含本机/LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、稽核记录、SIEM 转送、REST API 与 MCP 接口。部分工具（会议摘要、公文撰擬、LLM 段落重排、发票判读）可选调用 LLM，标注需 OxOffice/LibreOffice 的工具依赖 Office 引擎，其余 28 个工具仅需 PDF/纯文字/图片处理能力。数据留在本地，不上云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个文件处理工具整合于单平台，Linux/macOS/Windows 可运行
- 企业功能：LDAP/AD 认证、SSO、RBAC、稽核记录、SIEM 转送（syslog/CEF/GELF）
- MCP 接口支持 Claude Code / Codex / OpenCode 调用非 LLM 工具
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），支持外部 GPU 识别服务器

## 适用场景

- 企业内网自架文件处理站，多人使用并管控权限
- 公文/报告的表单填写、用印与核准流程管理
- 扫描件 OCR 识别、去识别化与送件前检核
- 台灣電子發票與乘車證明的批次整理與報帳

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-17", "2026-12-23"]
    y-axis "stars" 250 --> 255
    line [251, 253, 254, 254]
```

2026-11-24 251 → 2026-12-23 254（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `067723571b3e` · [字段定义](../../DATASET.md)*
