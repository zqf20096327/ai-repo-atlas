# alexander-spies/ng-origin

⭐ 3 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/alexander-spies/ng-origin) · [官网](https://alexander-spies.github.io/ng-origin/) · 个人维护

**Alt+Click 复制 Angular 元素来源的开发工具，供 AI 编码代理与 bug 报告使用**

面向 Angular 开发态应用的调试工具库：按住 Alt（或配置的修饰键）点击页面元素，即可把该元素的路由、组件、源码文件位置、CSS 选择器锚点及 ngx-translate 翻译键组成的纯文本 origin 块复制到剪贴板，供粘贴给 AI 编码代理或写入 bug 报告。仅在 dev 模式运行，生产构建会移除运行时；运行时在应用启动后懒加载为独立 chunk。支持自定义修饰键、类前缀映射库包、断点、脱敏正则与上下文注入，并提供 window.ngOrigin 编程接口与 localStorage 开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Alt+Click 复制元素的路由、组件、源文件与选择器锚点信息块
- 可选 ngx-translate 入口解析元素文本对应的翻译键（三级匹配）
- 支持修饰键、类前缀、断点、上下文与脱敏规则等配置
- 提供 window.ngOrigin.last / describe() 供测试与 Playwright 脚本调用

## 适用场景

- 给 AI 编码代理粘贴元素来源上下文以定位代码
- bug 报告中附上组件与源码位置
- 查找界面文案对应的翻译键

## 场景标签

 · 领域:前端开发工具/Angular 调试

## 证据(README 行号)

> L11: Alt+Click (⌥ Click on macOS) any element in an Angular dev app to copy where it comes from: route, component, file,
> L151: - Peer dependencies: `@angular/core` and `@angular/router` `^20.0.0 || ^21.0.0 || ^22.0.0`. In an app without a ro
> L160: No data leaves the page. The tool makes no network requests, posts no messages to other windows and writes no stor

## 星数曲线

```mermaid
xychart-beta
    title "alexander-spies/ng-origin 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1f94c5e85c4a` · [字段定义](../../DATASET.md)*
