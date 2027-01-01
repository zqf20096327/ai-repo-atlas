# ProWorksCorporation/TinyMCE-Umbraco

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) · 组织维护

**为 Umbraco CMS 16+ 恢复 TinyMCE 富文本编辑器的包**

NuGet 形式分发的 Umbraco CMS 属性编辑器包，将 TinyMCE 富文本编辑器带回 Umbraco 16/17/18（18.3.0+），并阻止 Umbraco 迁移到默认 TipTap 编辑器。通过 appsettings.json 或环境变量提供集中配置（插件、toolbar、CustomConfig 与 Data Type 设置合并规则），支持 TinyMCE Premium 插件（需订阅）。可配置 OpenAI key 启用编辑器 AI 助手，key 仅存于服务端，请求经后端代理端点转发并记录日志。默认捆绑 TinyMCE 6.8.x，README 列出相关 XSS 公告及升级到 7/8 的指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Umbraco 16/17/18 的 TinyMCE RTE 属性编辑器
- appsettings.json 集中配置，CustomConfig 与 Data Type 设置定义合并/覆盖规则
- AI 助手经服务端代理调用 OpenAI，key 不下发浏览器并记录请求日志
- 文档化捆绑 TinyMCE 6.8.x 的已知安全公告与升级到 7/8 的路径

## 适用场景

- 将 Umbraco 15/17 站点迁移到 16/18 时保留 TinyMCE 富文本编辑器
- 集中管理全站 TinyMCE 插件、toolbar 与合法 HTML 元素配置
- 在编辑器中启用带订阅的 TinyMCE Premium 插件
- 让后台编辑人员使用服务端托管 key 的 AI 辅助写作

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: This package brings the TinyMCE Rich Text Editor (RTE) back to Umbraco CMS. This version requires Umbraco 18.3.0 or 
> L9: It also supports the use of TinyMCE Premium plugins with a valid subscription. Additional features include streamlin
> L122: |openAiApikey|key string|None|The ChatGPT API Key found in your account. This will enable a default implementation
> L164: **The OpenAI key stays on the server.** The AI assistant sends each request to this package's own back-office endp

## 星数曲线

```mermaid
xychart-beta
    title "ProWorksCorporation/TinyMCE-Umbraco 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3b0b26b3ac3d` · [字段定义](../../DATASET.md)*
