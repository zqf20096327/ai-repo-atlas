# blowhorn-ai/tells

⭐ 19 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/blowhorn-ai/tells) · 组织维护

**检测浏览器机器人信号与指纹的免费在线检查与 CLI/API**

一个以 Cloudflare Worker 运行的浏览器自动化检测服务，从服务端请求头、浏览器 navigator/Canvas/WebGL/字体等指纹、跨上下文一致性、行为打分等维度收集信号，输出 0-100 分与一句话判定。用户可在网页上检测自己的浏览器，也可将 Playwright/Puppeteer/Selenium 脚本指向它读取 JSON 结果；提供 /api/check、/api/report 等 HTTP API、npm/Homebrew 安装的 CLI、报告对比页与校准脚本。README 给出标注集上的召回率数据（26/39）并说明阈值校准依赖人工运行样本的局限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端+浏览器+跨上下文（Worker/iframe）多类信号检测
- 指纹保护检测：识别 Canvas/WebGL 等表面的随机化/阻断状态
- 提供 /api/check、/api/report 等 JSON API 与 schema 文件
- npm/Homebrew CLI 与 npx 免安装运行方式

## 适用场景

- 检测自己的浏览器暴露了哪些机器人识别信号
- 用 Playwright/Puppeteer/Selenium 脚本调用 API 查看被识别情况
- 对比两份保存的报告找出指纹差异
- 浏览器自动化脚本上线前检查是否被判定为 bot

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Am I a Bot?** A free check of what websites can see about your browser: the bot-detection and fingerprinting signa
> L5: It runs at tells.blowhorn.ai as one Cloudflare Worker with static assets. Use it to test your own browser, or point 

## 星数曲线

```mermaid
xychart-beta
    title "blowhorn-ai/tells 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-20", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 20
    line [12, 13, 14, 15, 16, 17, 19, 19]
```

2026-12-02 12 → 2026-12-31 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `73bb8fcfe6f1` · [字段定义](../../DATASET.md)*
