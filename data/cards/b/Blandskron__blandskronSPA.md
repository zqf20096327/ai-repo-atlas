# Blandskron/blandskronSPA

⭐ 5 · Python · 推送 2026-12-25 · [GitHub](https://github.com/Blandskron/blandskronSPA) · [官网](https://blandskron.cl/) · 组织维护

**智利软件与AI咨询公司 BLANDSKRON 的官方企业网站（Django）**

BLANDSKRON SpA 的商业官网，基于 Django 6.0 与 Python 3.13 构建，采用 Agent-First 工程方法：包含 8 个解决方案目录页、Blandskron Lab 自有项目展示、BEAIF 企业 AI 框架文档区、客户案例管理与线索表单（带反垃圾保护、CSV 导出）、双语产品区及 SEO/无障碍（WCAG 2.2 AA）支持。部署目标为 cPanel/Phusion Passenger 与 Docker，CI 覆盖单元与 E2E 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个解决方案目录页与 BEAIF 企业 AI 框架文档区（CC BY 4.0，PDF/Word/Excel 模板与记录）
- 线索管理：Lead 模型、CSV 导出、CSRF/honeypot/时间戳/速率限制等反垃圾机制
- SEO 与结构化数据：JSON-LD、sitemap、robots.txt、llms.txt、security.txt
- Playwright + axe-core 在 5 个宽度与 2 个主题下做 WCAG 2.2 AA 验证

## 适用场景

- 作为企业官网展示软件与 AI 咨询服务并接收潜在客户表单
- 以 Docker 本地运行或部署到 cPanel/Phusion Passenger
- 发布带下载与文档的开源产品子站点（KronCode/KronFlow）

## 场景标签

 · 领域:企业网站/营销

## 证据(README 行号)

> L3: Sitio comercial corporativo de **BLANDSKRON SpA** (`https://blandskron.cl`), empresa chilena de ingeniería de softwa
> L5: Construido con **Django 6.0** y **Python 3.13**, diseñado bajo una arquitectura **Agent-First & Human-Friendly**: do
> L23: - **Portada corporativa (`/`):** hero con diagrama de arquitectura *Agente + RAG*, 8 líneas de solución, pilares y 

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/blandskronSPA 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-17 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `06b31552d2fb` · [字段定义](../../DATASET.md)*
