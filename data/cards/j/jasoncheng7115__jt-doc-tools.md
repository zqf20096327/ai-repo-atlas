# jasoncheng7115/jt-doc-tools

⭐ 257 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源 PDF/Office 文件处理平台，55 个工具整合**

整合式 PDF / Office 文件处理平台，以浏览器界面提供 55 个工具：合并、拆分、转档、OCR、去识别化、差異比对、逐句翻译、电子发票处理、逐字稿与会议摘要等。企业功能包括本机/LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、稽核记录、SIEM 转送与 REST API，另提供 MCP 接口供 Claude Code 等调用不需 LLM 的工具。部分工具依赖 OxOffice/LibreOffice 引擎（安装脚本自动处理）。Linux/macOS/Windows 可单机或内网架站，数据不上云。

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

- 55 个 PDF/Office 工具整合，安装脚本自动处理 OxOffice/LibreOffice 依赖
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），支持外部 GPU 识别服务器部署
- 企业功能：LDAP/AD 认证、SSO、RBAC、稽核记录、SIEM 转送、REST API、MCP 接口
- 可选用印申请流程（多关核准、保管人用印）与浏览器办公文件编辑器

## 适用场景

- 内网自架文件处理平台，批量做 PDF 合并、转档、OCR 与去识别化
- 企业用印审批流程与稽核记录管理
- 扫描件 OCR 并接 LLM 校正后转 Markdown 做 RAG 预处理
- 台湾电子发票与乘车证明批量整理报帐

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L118: - **公文撰擬** [需 OxOffice/LibreOffice] — 白話需求寫成「簽」（主旨 / 說明 / 擬辦）或「函」（稱謂與期望語依行文關係決定），或依來文與你的辦理方向擬「簽辦意見」；**格式由程式排、內容由 L

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 250 --> 258
    line [251, 253, 254, 255, 257, 257]
```

2026-12-01 251 → 2026-12-30 257（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cbd6f7457307` · [字段定义](../../DATASET.md)*
