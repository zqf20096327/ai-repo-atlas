# jasoncheng7115/jt-doc-tools

⭐ 260 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源的 PDF/Office 文件处理平台，55 个工具**

整合式 PDF/Office 文件处理平台，整合表单填写用印、水印、合并拆分、转档、OCR、去识别化、差异比对、逐句翻译、电子发票处理等 55 个工具，数据不上云。企业功能包含本机/LDAP/AD 认证、SSO、RBAC、审计记录、SIEM 转送与 REST API。AI 功能为部分工具的选项：OCR 的 LLM 段落重排与 typo 校正、会议摘要、公文撰拟由 LLM 生成内容（要求人工核对）。提供 MCP 接口供 Claude Code 等调用非 LLM 工具。Linux/macOS/Windows 可单机或内网架站。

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

- 55 个工具覆盖 PDF/Office 填单用印、水印、合并拆分、转档、去识别化等
- OCR 双引擎（EasyOCR 默认/Tesseract 备援），支持外部 GPU 识别服务器一键部署
- MCP 接口供 Claude Code/Codex/OpenCode 调用工具，AI 用印逐颗章核准
- 企业认证（LDAP/AD/SSO）、RBAC、审计记录、SIEM 转送

## 适用场景

- 自架内网文件平台给多人处理 PDF 与办公文档
- 公文签核、用印申请与收发文登记流程数字化
- 扫描件 OCR 成可搜索文本并去识别化
- 台灣電子發票與交通票證整理報帳

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-24", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 252 --> 261
    line [253, 254, 255, 257, 260, 260]
```

2026-12-04 253 → 2027-01-02 260（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7282694195bd` · [字段定义](../../DATASET.md)*
