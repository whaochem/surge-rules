# Surge 规则集

在 GitHub 的 `main` 分支编辑对应的 `.list`。每行一条匹配条件，例如 `DOMAIN,example.org` 或 `DOMAIN-SUFFIX,example.org`。策略与优先级由客户端引用位置决定。只收录公开规则，请勿提交私人地址、完整配置或凭据。

| 文件 | 用途与策略 |
| --- | --- |
| [ads-extra.list](ads-extra.list) | 补充广告拦截，双端 REJECT，扩展匹配 |
| [proxy-exceptions.list](proxy-exceptions.list) | 广告拦截前的 Proxy 例外，普通匹配。只收录 WHOER 检测后缀 `whrq.whoer.net` 和 `tcp.whoer.net`，普通站点另列。 |
| [direct-exceptions.list](direct-exceptions.list) | 双端 DIRECT 例外，普通匹配 |
| [orca-proxy.list](orca-proxy.list) | Mac 应用域名走 Proxy，登录例外优先，普通匹配 |
| [cloud-transfers.list](cloud-transfers.list) | 网盘文件传输和 Drive API，普通匹配。排在广告和账号规则之后、Apple、Microsoft 和流媒体通用规则之前。与 `downloads.list` 重叠的两条直链由客户端在通用下载前单独分流。 |
| [cloud-storage.list](cloud-storage.list) | 双端云盘策略，保留各端的下载和网页登录优先级，普通匹配 |
| [accounts-global.list](accounts-global.list) | 海外账号走家宽，普通匹配 |
| [payments-cn.list](payments-cn.list)、[payments-global.list](payments-global.list) | 国内支付直连，海外支付走专用策略 |
| [ai-cn.list](ai-cn.list)、[ai-global.list](ai-global.list)、[AIGC-without-Claude.list](AIGC-without-Claude.list) | 国内 AI 直连，海外 AI 走各端指定策略，后两份在 iOS 扩展匹配 |
| [claude.list](claude.list) | iOS 专用家宽策略，扩展匹配 |
| [downloads.list](downloads.list)、[model-downloads.list](model-downloads.list) | 普通下载与模型下载走下载策略 |
| [academic.list](academic.list) | 学术数据库走校园策略 |
| [GlobalMedia-without-Claude.list](GlobalMedia-without-Claude.list) | 流媒体策略 |

请把普通匹配和扩展匹配分开维护。列表中任一域名启用 `extended-matching` 会让整份列表的域名都匹配 SNI 和 HTTP Host。保留现有 IP 规则的 `no-resolve`，不要把检测网站加入拦截列表。

两端均采用 [Surge 默认更新间隔](https://manual.nssurge.com/rules/overview.html) 86400 秒（24 小时）。提交后如需立即生效，先确认 GitHub Raw 已显示新版，再在各端 Surge 的「外部资源」中按对应文件名更新并核对更新时间。Mac 也可用 `surge-cli external-resource list` 查找该 URL 对应的 key，再运行 `surge-cli external-resource update <key>`。用 `surge-cli rule match <域名>` 检查命中的列表和策略。
