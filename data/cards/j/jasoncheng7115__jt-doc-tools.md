# jasoncheng7115/jt-doc-tools

⭐ 253 · HTML · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架式 PDF/Office 文件处理平台，54 个工具整合文档工作流**

自架、开源（AGPL v3）的整合式 PDF/Office 文件处理平台，覆盖填单用印、水印、合并拆分、转档、扫描拼合、去识别化、差异比对、逐句翻译、电子发票处理、OCR 等工具。企业功能含本机/LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、稽核记录、SIEM 转送、REST API 与 MCP 接口。数据不上云，Linux/macOS/Windows 可单机或内网架站。部分工具需 OxOffice/LibreOffice 引擎，AI 相关功能（公文撰拟、会议摘要等）为可选项，多数工具不依赖 LLM。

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

- 54 个工具整合 PDF/Office 处理流程，28 个工具无需 Office 引擎
- 本机/LDAP/AD 认证、SSO、RBAC、稽核记录与 SIEM 转送
- OCR 双引擎（EasyOCR 预设/Tesseract 备援），支持外部 GPU 识别服务器
- MCP 接口供 Claude Code/Codex/OpenCode 调用工具，AI 用印逐颗章核准

## 适用场景

- 企业内网自架文档处理平台，数据不出内网
- 公文/标书场景的用印申请、骑缝章与页面尺寸统一
- 扫描件批量 OCR 并转为可搜索 PDF
- 台湾电子发票 QR Code 批量解出并导出报帐表格

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，54 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L123: - **名片辨識**（Beta）— 名片照片或掃描檔一次匯入（手機可以連拍），一張照片放好幾張名片也能自動切卡（可拖四角修正），辨識姓名 / 公司 / 職稱 / 電話 / 分機 / Email / 統編 / 地址（繁中＋英文，也

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-12-03", "2026-12-05"]
    y-axis "stars" 244 --> 254
    line [246, 245, 246, 247, 248, 250, 251, 253, 253]
```

2026-11-02 246 → 2026-12-05 253（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `81c8494c8015` · [字段定义](../../DATASET.md)*
