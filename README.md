# 晚安 Surge 配置

面向 Surge 6（iOS/macOS）的公共分流配置：包含常用服务分流、广告与隐私规则，以及可选的脚本与重写规则。

## 订阅链接

| 平台 | 配置链接 |
| --- | --- |
| macOS | `https://raw.githubusercontent.com/iFaNGMiNGi/Surge-Config/main/Surge-Mac.conf` |
| iOS | `https://raw.githubusercontent.com/iFaNGMiNGi/Surge-Config/main/Surge-iOS.conf` |
| Clash Verge Rev | `https://raw.githubusercontent.com/iFaNGMiNGi/Surge-Config/main/Clash-Verge.yaml` |

在 Surge 中选择“从 URL 下载配置”，粘贴对应链接即可。

## 开始使用

### Surge

导入 Mac 或 iOS 配置后，在 `[Proxy]` 添加自己的节点，并将节点加入“代理”策略组。

### Clash Verge Rev

导入 `Clash-Verge.yaml` 后，在 `proxies` 添加自己的节点，并把节点名称加入“代理”策略组。

## 说明

- 本仓库不提供代理服务、节点、账号、证书或订阅 Token。
- 第三方规则、图标与脚本继续使用各自的上游地址。
