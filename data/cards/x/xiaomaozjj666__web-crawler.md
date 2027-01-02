# xiaomaozjj666/web-crawler

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xiaomaozjj666/web-crawler) · [官网](https://xiaomaozjj666.github.io/web-crawler/) · 个人维护 · 中文 README

**给开发者的隐身网页采集库：自适应选择器、TLS 隐身与 JS 逆向**

面向开发者的 Python 网页采集与安全研究工具集。核心为基于 lxml 的自适应解析器（站点改版后按元素指纹重新定位）、curl_cffi 的 TLS/JA3 指纹隐身 HTTP、Playwright/Chromium JS 渲染，以及回调式 Spider 框架（去重、重试、robots.txt、AIMD 自适应并发）。AI 部分包括自然语言转 CSS 选择器的 AIExtractor、基于 Camoufox 与 DeepSeek 的 JS 逆向 Agent、图片验证码求解链（ddddocr→模板匹配→视觉 LLM）。提供本地 Web UI、Windows 桌面程序、MCP 服务与 Docker 接入；默认全入口 SSRF 防护，仅限授权用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lxml 自适应选择器：站点改版后按保存的指纹重新定位元素
- curl_cffi 重放浏览器 TLS/JA3 指纹，缺失时降级 httpx
- JS 逆向 Agent：观察-思考-行动循环注入 JS Hook 并由 LLM 反混淆签名算法
- 验证码求解按 ddddocr→numpy 模板匹配→LLM Vision 降级，处理 hCaptcha/reCAPTCHA/GeeTest

## 适用场景

- 对自己拥有或已授权的站点做隐身数据采集
- 站点改版后无需重写选择器，靠指纹自动重定位
- 逆向目标站点的加密参数与签名算法
- 把网页正文提取为 Markdown 作为 LLM 输入

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Scrapling 风格的隐身网页爬虫库：**自适应选择器**、**TLS 指纹隐身 HTTP**、**JS 渲染**与**回调式 Spider 框架**，另附一套应用层资源下载器与本地 Web UI。
> L124: 本库是**面向开发者的隐身网页采集与安全研究工具集**，把两套能力放在同一个包里，方便做端到端的研究与自动化：
> L104: - **JS 逆向 Agent** — `ReverseAgent` 通过 **观察 → 思考 → 行动** 循环（`CamoufoxFetcher` + DeepSeek-V4.1-Flash）逆向目标站点的加密逻辑：注入 J

## 星数曲线

```mermaid
xychart-beta
    title "xiaomaozjj666/web-crawler 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9c49318c085e` · [字段定义](../../DATASET.md)*
