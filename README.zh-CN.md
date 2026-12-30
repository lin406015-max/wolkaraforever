# WolkaraForever 中文指南（国服向）

> 本仓库 Fork 自 [jklock/wolkaraforever](https://github.com/jklock/wolkaraforever)，在原项目基础上补中文说明。
> WolkaraForever 是一个 iOS 启动器：App 本身不带游戏文件，它引导下载暴雪官方客户端并在本机运行，不是串流。

## 先说清门槛，别白折腾

- **设备**：实测多为 iPhone 16 Pro / iPad Pro 等新机。iPhone 11 这类老机型芯片和存储大概率跑不动。
- **存储**：游戏文件约 70GB，先确认手机有足够空间。
- **JIT**：需要开启 JIT 才能运行，免费 Apple ID 路线可参考社区 Fork（TecN01R 版，内置 StikJIT、Linux 签名）。
- **账号风险**：非官方支持，暴雪可能检测，有封号风险。别用主号试。
- **国服**：原项目区域设置包含 China / 简体中文选项，但国服登录流程（网易战网）未在本文实测，选区时在 Region / Locale 里选 China，语言选简体中文；登录不上先看原项目 Issues，不要反复试密码。

## 安装路线（二选一）

### 路线一：有 Mac，自己编译（原项目官方路线）

需要 Apple 芯片 Mac、Xcode、付费 Apple Developer 会员、设备开开发者模式。按原仓库 README 的 install.sh 流程走。

### 路线二：没 Mac，免费 Apple ID（社区 Fork）

社区版提供未签名 IPA，可导入 LiveContainer 或用免费 Apple ID 签名，内置 JIT。下载只认 GitHub Release，别用来路不明的转包。

## 使用要点

- 首次打开选游戏版本、区域（国服选 China）、语言（简体中文），等它下载校验完再进游戏。
- 改语言可能要额外下载文件，留够空间和 Wi-Fi。
- 帧率上限建议开 Automatic，电池供电自动降到 30 帧，少发热。
- 触屏、键盘、手柄都能用；长时间玩建议接手柄。

## 常见问题

- **打不开 / 闪退**：多半是 JIT 没开或签名过期，先刷新签名、确认 JIT 状态。
- **下载不动**：换 Wi-Fi，确认剩余空间大于 70GB。
- **登录被拒**：国服走网易战网，和国际服 Battle.net 不是一套，区域别选错。

## 许可与声明

遵循原项目许可。本项目与暴雪、网易、苹果均无关联。游戏文件版权归暴雪所有，本仓库不包含任何游戏文件。
