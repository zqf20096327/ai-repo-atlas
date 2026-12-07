# manticore-projects/aurscan

⭐ 165 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/manticore-projects/aurscan) · [官网](https://manticore-projects.com/aurscan/README.html) · 组织维护

**AUR 包安装前的恶意 PKGBUILD 扫描器**

面向 Arch Linux AUR 用户的恶意包扫描工具：在 yay/paru 下载源码之后、makepkg 执行之前拦截 PKGBUILD、.install scriptlet、.SRCINFO 与辅助脚本。采用两阶段机制——离线静态规则匹配已知攻击签名，随后由模型结合规则命中与 AUR 声誉做判断；未配置模型时静态规则仍输出 fail-closed 判定，可完全离线使用。以 Go 编译的单静态二进制分发，提供 CLI 与 yay/paru 包装器，通过自签名 pacman 仓库安装，README 提示该扫描只是额外防护层而非保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载后、构建前拦截扫描 PKGBUILD 与 .install scriptlet
- 静态规则（离线零成本）+ 模型判断的两阶段判定，无模型时 fail-closed
- 支持 yay v13+ 原生 Lua hook、paru PreBuildCommand、以及 syay/sparu 包装器三种接入路径
- 通过签名 pacman 仓库分发，x86_64 与 aarch64 均有发布

## 适用场景

- 安装 AUR 包前自动扫描其构建脚本是否恶意
- 批量升级（yay -Syu）时拦截可疑的 AUR 依赖
- 完全离线环境下仍依赖静态规则获得 fail-closed 判定

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: A Claude, Codex, or local model reads the `PKGBUILD` for you and blocks the build if it looks hostile.
> L16: Reading a PKGBUILD yourself only catches the attacks you already recognise. aurscan reads the package's `PKGBUILD`,
> L29: Two stages do the work. Fast, offline **static rules** catch the known campaign signatures at zero cost. Then a **m

## 星数曲线

```mermaid
xychart-beta
    title "manticore-projects/aurscan 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 158 --> 167
    line [159, 161, 162, 163, 164, 165, 166, 165, 165]
```

2026-11-07 159 → 2026-12-07 165（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9f8b250a2733` · [字段定义](../../DATASET.md)*
