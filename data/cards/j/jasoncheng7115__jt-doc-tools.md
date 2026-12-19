# jasoncheng7115/jt-doc-tools

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架的 PDF/Office 文件处理平台，55 个工具整合**

以 Python 实现、支持 Linux/macOS/Windows 单机或内网架站的文件处理平台，提供填单用印、合并拆分、转档、OCR、去识别化、发票处理、逐句翻译等 55 个工具，数据不上云。企业功能包括本机/LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、稽核记录、SIEM 转送、REST API 与 MCP 接口。部分工具标注需另装 OxOffice/LibreOffice 引擎；OCR 默认 EasyOCR、备援 Tesseract，多个工具提供可选 LLM 辅助（摘要、校正、公文撰拟），AI 为可选功能而非核心。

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

- 55 个 PDF/Office 工具整合，28 个无需 Office 引擎
- 企业认证体系：LDAP/AD、SSO（OIDC+SAML）、RBAC、稽核记录、SIEM 转送
- OCR 双引擎（EasyOCR/Tesseract），支持外部 GPU 识别服务器部署
- MCP 接口供 Claude Code/Codex/OpenCode 调用工具

## 适用场景

- 公司内部自架文件处理与用印流程平台
- 扫描 PDF 与图片批量 OCR 并可搜尋复制
- 台湾电子发票报帐与乘车证明整理
- 敏感文件去识别化后供测试或外部报表使用

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac
> L124: - **名片辨識**（Beta）— 名片照片或掃描檔一次匯入（手機可以連拍），一張照片放好幾張名片也能自動切卡（可拖四角修正），辨識姓名 / 公司 / 職稱 / 電話 / 分機 / Email / 統編 / 地址（繁中＋英文，也

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-17", "2026-12-19"]
    y-axis "stars" 250 --> 255
    line [251, 253, 254, 254]
```

2026-11-20 251 → 2026-12-19 254（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `397b2c9cb6c8` · [字段定义](../../DATASET.md)*
