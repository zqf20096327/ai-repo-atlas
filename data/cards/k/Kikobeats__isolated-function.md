# Kikobeats/isolated-function

⭐ 24 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Kikobeats/isolated-function) · [官网](https://isolated-function.js.org/) · 个人维护

**给 AI agent/插件安全执行用户自定义 JS 函数的隔离库**

Node.js 库，把用户可定制的函数模板放入独立子进程执行：默认最小权限（限制文件系统、网络、worker、子进程），支持内存与超时（SIGKILL/RLIMIT_CPU）限制，解析代码中的 require/import 自动安装依赖并用 esbuild 打包，可用 allow.dependencies 白名单限制依赖，返回结果、日志、错误与 CPU/内存/各阶段耗时剖析数据。定位为进程级隔离，非 VM/microVM，执行多租户恶意代码时建议搭配容器/gVisor 等更强边界。典型场景包括 AI agent 函数模板、webhook 转换与自动化规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立进程执行 + Node.js Permission Model 限制文件/网络/子进程访问
- 自动解析 require/import 并用 esbuild 打包，依赖跨执行复用
- 内存（V8 堆）与墙钟/CPU 双重超时限制，返回执行剖析数据
- allow.dependencies 依赖白名单，包安装不执行生命周期脚本

## 适用场景

- 让 AI agent 运行生成的函数模板而不暴露主进程
- 产品允许用户编写插件或自动化规则
- 执行不可信的 webhook 转换代码
- 多租户场景下在容器内配合运行用户脚本

## 场景标签

 · 领域:开发工具/代码执行安全

## 证据(README 行号)

> L21: That code might be a function template for an AI agent, a customer-defined workflow, a plugin, a webhook transform,
> L44: - run untrusted code in a separate process

## 星数曲线

```mermaid
xychart-beta
    title "Kikobeats/isolated-function 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-28"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-29 23 → 2026-12-28 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d8a047bc60eb` · [字段定义](../../DATASET.md)*
