# smanx/dsh-proxy

⭐ 33 · TypeScript · MIT · 推送 2026-10-28 · [GitHub](https://github.com/smanx/dsh-proxy) · [官网](https://github.com/smanx/dsh-proxy/releases) · 个人维护 · 中文 README

**把本地 DSH 服务转发到局域网的 HTTP/WebSocket 反向代理**

面向 DeepSeek Harness（DSH）用户：把运行在 127.0.0.1:3080 的 DSH 服务通过 HTTP + WebSocket 反向代理暴露给局域网设备访问。提供两种形态：作为 DSH 插件（npm/GitHub/本地路径安装，随 dsh web 或桌面应用启停，带设置页面），或 Go/Node 单文件独立可执行版。支持 Basic Auth、Origin 对齐与 Host 改写、HTML 注入 crypto.randomUUID polyfill，以及 dsh 0.1.1+ 的 loopback 信任补丁。限制：桌面端只能经图形界面安装插件；默认凭据 admin/admin 需自行修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件版随 dsh web/桌面应用启停，无需单独进程，带局域网代理设置页面
- 独立版提供 Go（6-7 MB）与 Node SEA（83-119 MB）两个等价单文件可执行程序，覆盖 win/linux/macos 五平台
- Basic Auth 统一校验 HTTP 与 WS 握手，支持免 token 首次访问（默认关闭）
- 重写所服务 JS 以解除 LAN 访问下的设置页不可用提示

## 适用场景

- 在手机/平板等局域网设备上访问本机运行的 DSH 界面
- 给局域网代理加上用户名密码与启动 token 免粘贴
- 在无 Node 环境的机器上用单文件可执行程序起代理

## 场景标签

 · 领域:网络工具/代理

## 证据(README 行号)

> L5: HTTP + WebSocket 反向代理：把局域网端口转发到本地 DSH 服务 `127.0.0.1:3080`。
> L10: **推荐 DSH（DeepSeek Harness）用户使用**：把代理作为插件装进 `web` 或 `desktop` profile，**随 `dsh web` / 桌面应用启停**，无需单独进程、无需下载可执行文件，带完整设

## 星数曲线

```mermaid
xychart-beta
    title "smanx/dsh-proxy 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 33, 33]
```

2026-12-01 32 → 2026-12-31 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `830691b45c4d` · [字段定义](../../DATASET.md)*
