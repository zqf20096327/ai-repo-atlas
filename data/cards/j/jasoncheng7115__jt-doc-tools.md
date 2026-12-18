# jasoncheng7115/jt-doc-tools

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源 PDF/Office 文件处理平台，55 个工具整合**

自架式 PDF/Office 文件处理平台（AGPL v3），整合 55 个工具：合并/拆分/旋转、水印、填单用印、转档、OCR、去识别化、差异比对、逐句翻译、电子发票处理、公文撰拟等。企业功能含本机/LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、稽核记录、REST API 与 MCP 接口。多数功能不需要 LLM；AI 用于可选功能如公文撰拟的 LLM 撰写、会议摘要、OCR 校正等。支持 Linux/macOS/Windows 单机或内网架站，数据不上云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个工具整合：合并/拆分/水印/转档/OCR/去识别化/加密
- 企业功能：LDAP/AD 认证、SSO、RBAC、稽核记录、REST API、MCP
- OCR 双引擎（EasyOCR 默认/Tesseract 备援），支持外部 GPU 识别服务器
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具

## 适用场景

- 企业内网自架文档处理平台，填单用印走审批流程
- 扫描件 OCR 识别与可搜索化处理
- 台湾电子发票 QR Code 批量整理报帐
- 敏感文件去识别化与加密备份

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-17", "2026-12-18"]
    y-axis "stars" 250 --> 255
    line [251, 253, 254, 254]
```

2026-11-19 251 → 2026-12-18 254（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `28d71cb2101c` · [字段定义](../../DATASET.md)*
