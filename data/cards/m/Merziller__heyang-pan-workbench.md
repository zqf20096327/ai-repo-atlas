# Merziller/heyang-pan-workbench

⭐ 15 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Merziller/heyang-pan-workbench) · [官网](https://github.com/Merziller/heyang-pan-workbench/releases/tag/v1.0.0) · 个人维护 · 中文 README

**网盘资源聚合换链工作台：为多网盘用户提供搜源、加工与AI Agent调度**

基于纯原生 Node.js（零第三方运行时依赖）的多网盘资源聚合工作台：支持多源并发搜盘、扫码登录加号池、云端转存换链、本地文件清洗加工上传、上传校验后自动删源腾空间的循环流水线，以及 8+1 号池 SWRR 调度与容量熔断。内置 AI Agent 驾驶舱（38 工具），默认直连本机 Magpie 端点，亦支持任意 OpenAI 兼容 BYOK 模型。提供 Windows 绿色版、源码与 Docker 三种启动方式，可部署于本机、笔记本、云服务器与 NAS。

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

- 6 大国内网盘 HTTP 直传/转存/换链与 12+ 网盘免登录测活
- 扫码登录自动提取凭据并 AES-256-GCM 加密入库
- 上传校验 100% 通过后自动删源的四道防误删铁律
- AI Agent 驾驶舱 38 工具，SSE 全链条透明展示

## 适用场景

- 把外部搜索源的分享链接批量换为自有账号的链接
- 旧笔记本挂机做 24 小时上传加工节点并循环腾空间
- 在 NAS 上自动监听热文件夹加工并上传网盘
- 通过 MCP 客户端对话方式调度网盘号池操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **一套零第三方运行时依赖的纯原生 Node.js 多网盘资源聚合、洗白加工、8+1 号池自动换链与真 AI Agent 领航工作台。**
> L91: 6. **真 AI Agent 领航驾驶舱（38 工具含 `auto_monetize_pipeline`）+ 50GB 双模跨盘 + 12 层递归检索**

## 星数曲线

```mermaid
xychart-beta
    title "Merziller/heyang-pan-workbench 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 16
    line [5, 10, 11, 12, 13, 15, 15]
```

2026-12-06 5 → 2026-12-26 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e34c0029feaa` · [字段定义](../../DATASET.md)*
