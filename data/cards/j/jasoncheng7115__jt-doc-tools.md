# jasoncheng7115/jt-doc-tools

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业自架的 55 合 1 PDF/Office 文件处理平台**

自架、开源（AGPL v3）的整合式 PDF / Office 文件处理平台，含页面编辑、合并拆分、转档、去识别化、加密、OCR、翻译等 55 个工具，另提供企业功能：LDAP/AD 认证、SSO、RBAC、稽核记录、SIEM 转送、REST API 与 MCP。AI 相关能力作为可选功能存在：LLM 摘要、公文撰擬、会议逐字稿、OCR 校正等。支持 Linux/macOS/Windows 一行安装，不上云、纯内网运行。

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

- 55 个文档工具整合，含去识别化、差異比对、电子发票处理
- 企业功能：LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、稽核记录、SIEM 转送
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具
- OCR 双引擎（EasyOCR/Tesseract），支持外部 GPU 识别服务器

## 适用场景

- 企业内部自架文件处理平台，处理盖章、水印、合并等日常文档
- 公文撰擬与逐句翻译，产出台湾公文格式草稿
- 扫描件 OCR 后变成可搜索 PDF，或转 Markdown 做预处理
- 报帐场景：电子发票、乘车证明批量整理成表格

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L118: - **公文撰擬** [需 OxOffice/LibreOffice] — 白話需求寫成「簽」（主旨 / 說明 / 擬辦）或「函」（稱謂與期望語依行文關係決定），或依來文與你的辦理方向擬「簽辦意見」；**格式由程式排、內容由 L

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `04c8891f71b1` · [字段定义](../../DATASET.md)*
