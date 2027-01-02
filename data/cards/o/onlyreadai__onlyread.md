# onlyreadai/onlyread

⭐ 115 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/onlyreadai/onlyread) · [官网](https://onlyread.ai) · 组织维护

**让浏览器 AI 代理只读不写的 Chrome 安全扩展**

面向把真实登录账号（邮箱、日历、工作工具）交给浏览器 AI 代理的用户，在网络层强制只读：纯写方法、表单提交、上传与 beacon 直接拒绝；单端点混用读写的站点由逐站解码器识别操作；其余不确定请求交给 AI 判定器（双模型复核），不确定即拒绝。默认仅在代理工作时启用，支持自有 OpenRouter/Vercel AI Gateway key 或托管的 OnlyRead Pro。依赖 Chrome 调试器 API，不支持 Firefox/Safari。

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

- 网络层拒绝 send/post/edit/delete 等写操作，在请求离开浏览器前拦截
- 四层判定：规则→逐站解码器→已复核判定缓存→AI 判定器（不确定即拒绝）
- 支持任意驱动 Chromium 浏览器的代理（扩展、AI 浏览器、自动化框架）
- 已在 100+ 站点测试，判定请求只发送去敏后的地址与正文预览

## 适用场景

- 让 AI 代理整理邮箱、总结会话、查找发票而不担心误发
- 给代理访问真实登录账号时防止提示注入导致的写操作
- 研究人员在 LinkedIn 等站点做只读调研

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L5: The **read-only mode** for AI agents in the browser. Hand any agent that drives your
> L33: Asking the model to be careful is not a guarantee. **OnlyRead enforces it below the model**, at the
> L78: OnlyRead guards the browser, not a particular agent. Any agent that acts in a Chromium browser with OnlyRead

## 星数曲线

```mermaid
xychart-beta
    title "onlyreadai/onlyread 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 102 --> 116
    line [105, 104, 103, 104, 105, 107, 108, 109, 111, 113, 114, 115, 115]
```

2026-12-04 105 → 2027-01-02 115（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8c0f9847acf3` · [字段定义](../../DATASET.md)*
