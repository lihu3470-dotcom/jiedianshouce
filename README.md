# 节点手册

> 代理工具、网络故障排查、机场公开资料与免费节点测试记录。

[访问节点手册](https://jiedianshouce.com/) · [机场公开资料](https://jiedianshouce.com/airports/) · [免费节点历史](https://jiedianshouce.com/free-nodes/archive/) · [代理工具教程](https://jiedianshouce.com/tools/)

## 最新更新

**2026-12-24**

- 新增 [Windows 11 关闭 Clash Verge Rev 开机启动后仍自动打开](https://jiedianshouce.com/articles/clash-verge-rev-startup-disabled-still-launches-windows-11/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-startup-disabled-still-launches-windows-11/)；深修[管理员自启后 TUN 短时断网旧文](https://jiedianshouce.com/articles/clash-verge-rev-windows-admin-startup-tun-disconnect/)，纠正上游提案状态。
- [12月24日免费节点记录](https://jiedianshouce.com/free-nodes/2026-12-24/)上线20份，覆盖15个已观察 IPv4 出口地区、9个公开来源；短测不保证当前可用。
- 50个生产文件、321个 sitemap 页面验收通过。机场榜单与枫叶详情保持稳定；Search Console 网页索引现值未取得。
- GitHub 仅记录公开方法、数量和验收结果，不存放节点配置、原始出口 IP 或未脱敏日志。

完整变更见 [CHANGELOG.md](CHANGELOG.md)，页面与主题对应关系见 [KEYWORD-MAP.md](KEYWORD-MAP.md)。
每日发布前后的强制检查见 [每日发布一致性清单](docs/DAILY-PUBLISH-CHECKLIST.md)。
已经发生过的问题及防复发规则见 [错误库](docs/ERROR-REGISTRY.md)。

## 我们在做什么

节点手册面向中文用户整理可复核的网络工具资料。内容重点包括：

- Clash Verge、v2rayN、v2rayNG、Shadowrocket、Surge、sing-box 等客户端的安装、导入与排错；
- 机场公开套餐、付款方式、线路描述、入口状态与风险提示；
- 免费节点候选的跨来源去重、双端连通测试、可选第三方佐证与历史归档；
- 出口 IP、ASN、地理位置、住宅/机房标签和 DNS 泄漏的核验方法；
- 订阅失败、TUN 断网、晚高峰变慢、连接成功但打不开网页等常见问题。

## 内容原则

1. **事实与宣传分开**：公开线路标签不等于本站实测，也不自动证明速度、稳定性或解锁能力。
2. **保留时间和来源**：价格、流量、入口、测试与风险记录注明核对时间和证据边界。
3. **失败结果同样保留**：未连通、请求失败率过高、地区冲突或测试未完成的节点不会包装成可用节点。
4. **保护敏感信息**：不公开私人订阅、令牌、账号、密码、支付信息或未脱敏日志。
5. **拒绝批量薄内容**：同一搜索意图使用一个主页面，更新必须增加真实数据、诊断步骤或原创分析。

## 免费节点测试口径

公开候选先按协议、服务器和端口去重，再进行服务器连通预筛。预筛通过只代表候选优先级，不代表节点合格。

当前正式发布采用双探针真实代理请求：站点 VPS 与另一台独立公网出口主机各完成 10 次 HTTPS 请求及一次固定小文件下载。两端均至少成功 9 次、固定下载均成功，并且至少两家 IP 地理来源一致，才可进入合格下载。10 次请求的失败比例称为**请求失败率**，不能写成网络丢包率。

海豚测速可作第三方佐证；只有确实完成测速并保存原始证据时，才报告其后端、排序、类型和丢包率。未完成时明确说明，不以自有测试冒充海豚结果。

历史节点可能随时失效。日期文章保存的是当日结果，不代表今天仍然可用。

更完整的筛选、去重、证据与发布边界见 [免费节点测试方法](FREE-NODE-METHODOLOGY.md)。

## 机场资料核验

机场页面重点记录以下可核对字段：

| 字段 | 核验方式 |
| --- | --- |
| 公开入口 | HTTP 状态、最终跳转和核对时间 |
| 套餐价格 | 官方公开页或结算页，不把年付折算冒充月付 |
| 流量与倍率 | 标称流量、节点倍率、重置周期和有效期分别记录 |
| 线路描述 | 保留“服务方标注”层级，不推断完整物理拓扑 |
| 支付方式 | 区分支付宝、微信、USDT、PayPal及其退款和到账限制 |
| 解锁能力 | 只有带节点、地区、时间、登录状态和截图的测试才写成本站结果 |
| 风险 | 区分 403、临时故障、入口迁移与有证据的停运信息 |

## 重要入口

- [新手入门](https://jiedianshouce.com/start/)
- [机场评级与公开资料](https://jiedianshouce.com/airports/)
- [机场选择器](https://jiedianshouce.com/airport-selector/)
- [免费节点](https://jiedianshouce.com/free-nodes/)
- [免费节点历史](https://jiedianshouce.com/free-nodes/archive/)
- [代理工具教程](https://jiedianshouce.com/tools/)
- [IP 检测](https://jiedianshouce.com/ip-check/)
- [问题排查](https://jiedianshouce.com/troubleshooting/)
- [全部文章](https://jiedianshouce.com/library/)

## 反馈与更正

如果发现页面中的公开入口、价格、流量、客户端版本或测试证据已经变化，请提交 Issue，并附上：

- 具体页面地址；
- 可公开核对的来源；
- 发现时间与时区；
- 不包含账号、订单、订阅令牌和个人信息的截图或说明。

本站不会根据单条匿名宣传、无法复现的截图或缺少时间的测速直接修改结论。

提交安全问题或截图前，请先阅读 [SECURITY.md](SECURITY.md)。

## 仓库同步规则

站点发生实质优化后，本仓库同步更新变更记录、主题页面映射和公开方法说明。仓库不会镜像生产站，也不会上传可直接连接的节点配置、私人订阅、令牌、账号、订单或未脱敏日志。

## 免责声明

本项目提供信息整理、测试方法和故障排查资料，不承诺任何第三方服务长期可用，也不构成购买、投资或安全保证。使用网络工具时请遵守所在地法律、服务条款和组织规定。
