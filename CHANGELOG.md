# 更新记录

## 2027-01-03

- 上线 Clash Verge Rev Linux 安装 TUN 服务遇到 `pkexec /dev/tty` 与 sudo 密码错误的[中文专项](https://jiedianshouce.com/articles/clash-verge-rev-linux-polkit-pkexec-no-tty/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-linux-polkit-pkexec-no-tty/)；深修[英文免费节点导入指南](https://jiedianshouce.com/en/articles/free-nodes-import-clash-verge-rev/)，保留 URL、标题、H1、canonical 和首次发布日期。#9183 是单用户 Fedora 45/niri 报告，未独立复现；pkexec 官方手册仅支持认证代理行为说明。
- [3日免费节点记录](https://jiedianshouce.com/free-nodes/2027-01-03/)发布20份，来自6个公开来源，覆盖14个已观察 IPv4 出口地区。13个公开源可读；跨历史去重后2677个新候选、240份真实代理预筛、188份通过、110份双出口正式测试、105份达到双端各至少9/10次HTTPS和固定103392字节下载门槛。入选合计本机200/200次、VPS199/200次HTTPS成功，下载40/40次成功；22个观察到的IPv4出口由两家地理来源核对一致。北京时间00:49:35—00:55:20短测、00:58:33—00:59:06地区复核。未做客户端实机导入、IPv6地区核验或海豚测速，短测不保证目前可用。
- F190审查指出的旧文FAQ过度断言已修正。48/48个发布文件线上字节一致，340/340个sitemap页面HTTP 200、单H1、自canonical；robots、搜索与机场两页HTTP 200，最新YAML含20份。官方SEO检查三页PASS，hreflang无重复或错配，机场榜单与枫叶详情哈希不变。IndexNow定向提交3个可索引页面，四个端点返回200、202、200、200。
- Search Console最近完整日为2026-12-31，12月25—31日全站85展示、2点击、CTR约2.35%；英文导入页6展示、0点击。查询表不完整，网页索引现值未取得。计划1月10日及1月17日观察；机场16个公开外链13个200、3个403，未改商业展示。

## 2027-01-02

- 上线 Clash Verge Rev KDE 托盘 Title 空白的[中文专项](https://jiedianshouce.com/articles/clash-verge-rev-kde-tray-title-empty/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-kde-tray-title-empty/)；深修[中文免费节点导入指南](https://jiedianshouce.com/articles/free-nodes-import-clash-verge-rev/)，保留其 URL、标题、H1、canonical 和结构化首次发布日期。#9182 是单用户报告，`set_title()` 原因未证实，本站未复现。
- [2日免费节点记录](https://jiedianshouce.com/free-nodes/2027-01-02/)发布20份，来自5个公开来源，覆盖20个已观察 IPv4 出口地区。13个公开源可读；跨历史去重后3092个新端点，240份真实代理预筛、124份通过，110份双出口各10次HTTPS请求与固定103392字节下载，104份双端达标。入选20份合计本机200/200次、VPS199/200次HTTPS成功，固定下载40/40次成功；20个出口由两家地理来源复核一致。北京时间12:21:31—12:29:12短测，12:32:28—12:32:57地区复核。短测不保证目前可用；未做客户端实机导入、IPv6地区核验或海豚测速。
- F190实际页面意见已修正。48/48个发布文件线上字节一致，338/338个sitemap页面HTTP 200、单H1、自canonical；robots、搜索与机场两页HTTP 200，最新YAML含20份。官方SEO检查3页PASS，hreflang无重复或错配；移动与桌面12个视口检查无溢出或破图。机场榜单与枫叶详情部署前后哈希不变。IndexNow定向提交3个可索引页面，四个端点均返回200。
- Search Console 最近完整日为2026-12-31，12月25—31日全站85展示、2点击、CTR约2.35%；中文导入页12展示、0点击、页面平均排名约1.9。查询列表不完整，网页索引现值未取得。计划1月9日与1月16日观察。机场16个公开外链13个200、3个403，未改商业展示。

## 2027-01-01

- 上线 Clash Verge Rev 轻量模式快捷键占用的[中文专项](https://jiedianshouce.com/articles/clash-verge-rev-windows-lightweight-hotkey-stuck/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-windows-lightweight-hotkey-stuck/)；深修[英文 IPC 超时指南](https://jiedianshouce.com/en/articles/clash-verge-rev-service-core-ipc-timeout-retry/)，保留原 URL、标题、H1、canonical 和首次发布日期 2026-11-14。#9165 仅为单用户报告，#9169 仍开放且未跑完整客户端，未确认正式版修复。
- [1日免费节点记录](https://jiedianshouce.com/free-nodes/2027-01-01/)发布20份，覆盖15个已观察 IPv4 出口地区、6个公开来源。13个公开源可读；跨本地历史去重后2780个新端点，240份真实代理预筛、184份通过，184份在两个公网出口各做10次 HTTPS 请求，175份两端请求与103392字节固定文件下载达标。入选20份合计本机198/200次、VPS199/200次HTTPS请求成功，固定下载40/40次成功；20个已观察IPv4出口由两家地区来源复核一致。北京时间00:05:14—00:15:42短测、00:20:36—00:21:05地区复核。Cloudflare下载目标曾返回403，统一改用本站同一静态文件，不将403写作节点丢包。短测不保证目前可用；未做客户端实机导入、IPv6地区核验或海豚测速。
- F190实际页面审查提出的旧文TUN建议、目录文字和节点地区标签已修正。48/48个发布文件与线上字节一致，336/336个sitemap页面HTTP 200、单H1、自canonical；robots、搜索及机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后哈希不变。官方SEO检查3页通过，hreflang无重复或错配。IndexNow定向提交3个可索引页面，四端点返回200、202、200、200。
- Search Console最近完整日为2026年12月29日，12月23—29日全站92展示、1点击；英文IPC旧页近7日3展示、0点击、平均排名24.7。网页索引现值未取得，不推断新文已收录。计划1月8日与1月15日复看。机场16个公开外链13个HTTP 200、3个403；403不代表停运，商业展示未改。

## 2026-12-31

- 上线 Clash Verge Rev 流式 YAML 生成 `type: reject` 的[中文专项](https://jiedianshouce.com/articles/clash-verge-rev-flow-yaml-generated-type-reject/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-flow-yaml-generated-type-reject/)；深修[英文远程配置无效指南](https://jiedianshouce.com/en/articles/clash-verge-rev-remote-profile-invalid-yaml/)，保留 URL、标题、H1、canonical 与首次发布日期 2026-11-14。#9155 仅为单用户报告，`v2.6.1+autobuild` 是复现请求，未被证明修复。
- [31日免费节点记录](https://jiedianshouce.com/free-nodes/2026-12-31/)发布20份，覆盖18个已观察 IPv4 出口地区、5个公开来源。13个公开来源可读；排除本地历史后2877个新端点，240份真实代理预筛、152份通过；110份在两个不同公网出口各做10次HTTPS请求与262144字节固定下载，53份经双端与地区初核合格，选20份。入选合计本机198/200次、VPS200/200次HTTPS请求成功，固定下载40/40次成功；19个不同IPv4出口经两家地区来源再次核验一致。北京时间02:45:18—02:51:20短测，02:53:12—02:53:44地区复核。未做客户端实机导入、IPv6出口地区核验或海豚测速，短测不保证目前可用。
- 48/48个发布文件线上字节一致、334个sitemap页面HTTP 200、单H1、自canonical；robots、搜索及机场两页HTTP 200。机场榜单与枫叶详情哈希不变；中英文新文及英文旧文的官方SEO检查通过，hreflang无重复或错配。
- Search Console 最近完整日为12月28日，12月22—28日全站88展示、0点击；网页索引现值未取得，不推断新文已收录。计划2027年1月7日和1月14日复看。机场16个公开外链13个HTTP 200、3个403；403不代表停运，商业展示未改。

## 2026-12-30

- 上线[Clash Verge Rev Intel Mac 安装后 helper 签名资源错误](https://jiedianshouce.com/articles/clash-verge-rev-macos-helper-signature-no-resources/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-macos-helper-signature-no-resources/)；深修[英文服务安装指南](https://jiedianshouce.com/en/articles/clash-verge-rev-service-install-failed/)，新增 macOS 分流并修正旧页无依据的清理建议，首次发布日期仍为2026-11-14。上游 #9129 为单用户报告；没有重启测试、维护者确认根因或通用修复。
- [30日免费节点](https://jiedianshouce.com/free-nodes/2026-12-30/)上线20份，覆盖20个已观察 IPv4 出口地区和7个公开来源。13个公开源可读，排除本地可查历史端点后3093个新候选；240份真实代理预筛、155份通过；110份在两个不同公网出口各做10次HTTPS请求及固定262144字节下载，70份双端达标并通过首次地区核验，最终选20份。入选配置合计398/400次HTTPS请求和40/40次固定下载成功；20个不同IPv4出口经两家地区来源复核。北京时间00:05:47—00:10:55短测、00:15:33—00:16:06地区复核；00:38:58上线。短测不保证当前可用，未做客户端实机导入、IPv6地区核验或海豚测速。
- 48/48个发布文件线上字节一致、332个sitemap页面HTTP 200、单H1、自canonical；robots、搜索及机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后哈希不变。新中英文页和深修旧页的官方SEO检查通过，hreflang检查无重复或错配；F190复审意见已逐项处理。
- Search Console 最近可用完整日为12月27日；12月21—27日全站87展示、0点击，网页索引现值未取得，不推断新文已收录。计划2027年1月6日与1月13日复看。机场16个公开外链13个HTTP 200、3个403；403不代表停运，商业展示未改。

## 2026-12-29

- 上线[Clash Verge Rev 更新 Mihomo 创建暂存文件报 os error 5](https://jiedianshouce.com/articles/clash-verge-rev-mihomo-upgrade-os-error-5/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-mihomo-upgrade-os-error-5/)；深修[os error 32 指南](https://jiedianshouce.com/articles/clash-verge-rev-windows-mihomo-upgrade-os-error-32/)，按暂存文件创建拒绝与文件发布共享冲突分流。上游 #9118 为单用户报告，本站未独立复现，未确认具体拒绝者或通用修复。
- [29日免费节点](https://jiedianshouce.com/free-nodes/2026-12-29/)上线20份，覆盖15个已观察 IPv4 出口地区、6个公开来源。13个公开源可读，排除本地可查历史端点后3097个新候选；240份真实代理预筛、132份通过；100份配置在两个不同公网出口各做10次HTTPS请求与固定262144字节下载，39份双端达标、38份首次地区核验合格。入选20份合计399/400次HTTPS请求成功、40/40次固定下载成功；19个不同IPv4出口由两家地理来源再次核对，部分配置共用出口。短测不保证当前可用；未做客户端实机导入、IPv6地区或海豚测速。
- 47/47个发布文件线上字节一致，330/330个sitemap页面HTTP 200、单H1、自canonical；robots、搜索及机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后哈希不变。IndexNow定向提交3个可索引页面，四端点返回200。F190完整预览复审接受了最终修订版。
- Search Console 最近可用完整日为12月26日；12月20—26日全站78展示、0点击，网页索引现值未取得，不推断新文已收录。计划2027年1月5日与1月12日复看。机场16个公开外链13个HTTP 200、3个403；403不代表停运，本批未改商业展示。

## 2026-12-27

- 上线[Clash Verge Rev 内网域名未走 system 的 nameserver-policy 排查](https://jiedianshouce.com/articles/clash-verge-rev-nameserver-policy-order-private-domain/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-nameserver-policy-order-private-domain/)；深修[DNS 故障总指南](https://jiedianshouce.com/articles/proxy-dns-failure/)，加入源配置、运行配置和实际 DNS 查询路径的分流。#9085 是单用户报告，显示顺序变化并未获确认是根因；本站未独立复现。
- [27日免费节点](https://jiedianshouce.com/free-nodes/2026-12-27/)上线20份，覆盖20个已观察 IPv4 出口地区、5个公开来源。13个公开源可读，跨历史去重后2733个新端点；240份真实代理预筛、174份通过；100份配置在两台不同公网出口主机上各做10次HTTPS请求与固定262144字节下载，90份双端达标，89份首次地区核验合格。入选20份共400/400次HTTPS请求成功、40/40次固定下载成功；北京时间00:13:51—00:19:29测试、00:22:19—00:22:53地区复核。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 50/50个发布文件线上字节一致，326个sitemap页面为HTTP 200、单H1、自canonical；robots、搜索与机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后文件哈希不变。英文YAML验证工具页补上与全站一致的统计标签，覆盖检查326/326页通过。IndexNow定向提交3个可索引页面，四个端点返回200。
- Search Console 最近可用完整日为12月24日；12月18—24日全站78展示、0点击，查询表仅露出“ipc error”1展示；网页索引现值未取得，不推断新文收录。计划2027年1月3日与1月10日复看。机场16个公开外链13个HTTP 200、3个403；受限入口为Nexitally、TAGSS和WgetCloud，403不代表停运，本批未改商业展示。

## 2026-12-26

- 上线[macOS iPhone USB 切到同手机 Wi-Fi 热点后 TUN 断流](https://jiedianshouce.com/articles/clash-verge-rev-macos-iphone-usb-wifi-handoff-tun-stops/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-macos-iphone-usb-wifi-handoff-tun-stops/)；深修[英文 TUN 总指南](https://jiedianshouce.com/en/articles/clash-verge-rev-tun-not-working/)，区分网络切换、直连基线、代理流量与 DNS 日志。#9091 是单用户间歇报告，开发补丁不代表正式版已修复；本站未独立复现。
- [26日免费节点](https://jiedianshouce.com/free-nodes/2026-12-26/)上线20份，覆盖20个已观察 IPv4 出口地区、7个公开来源。13个公开源可读、跨历史去重后3303个新端点；240份真实代理预筛、129份通过；两台不同公网出口主机对100份配置各做10次HTTPS请求及固定262144字节下载，93份双端达标、89份首次地区核验合格。入选20份共400/400次HTTPS请求成功、40/40次固定下载成功；北京时间12:09:09—12:18:55测试、12:21:14—12:21:48地区复核。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 49/49个发布文件线上字节一致、324个sitemap页面为HTTP 200、单H1、自canonical；robots、搜索与机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后文件哈希不变；16个机场公开外链13个HTTP 200、3个403，403不代表停运。IndexNow定向提交3个可索引页面，四个端点返回200。
- Search Console 最近可用完整日为12月24日；12月18—24日全站78展示、0点击；英文通用TUN页3展示、0点击。网页索引现值未取得，不推断新文收录；计划2027年1月2日与1月9日复看。全站统计标签检查323/324页通过，既有英文YAML验证工具页缺标签，后续单独修复。

## 2026-12-25

- 上线[macOS 全屏时 Clash Verge Rev 托盘菜单不弹出](https://jiedianshouce.com/articles/clash-verge-rev-macos-fullscreen-tray-menu-not-opening/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-macos-fullscreen-tray-menu-not-opening/)。上游 #9063 为单用户报告，菜单图标点击事件与可见菜单分开判断；单屏报告没有与 tray-icon #318 副屏提案确立共同根因。在[客户端教程](https://jiedianshouce.com/tools/clash-verge-rev/)增补三状态对照、脱敏日志要求和独立复现边界，修复既有故障索引误嵌入示意界面的结构，保持原URL、标题与H1。
- [25日免费节点](https://jiedianshouce.com/free-nodes/2026-12-25/)上线20份，覆盖20个已观察 IPv4 出口地区、8个公开来源。13个公开源可读，跨历史去重后3009个新端点；240份真实代理预筛、129份通过；100份在两台不同公网出口主机做各10次HTTPS请求与固定文件下载，87份双端达标、80份通过首次地区核验。入选20份共398/400次HTTPS请求成功、40/40次262144字节下载成功；北京时间04:09:00—04:14:44短测、04:18:20—04:18:52地区复核。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 48/48个发布文件与线上字节一致、322个sitemap页面验收通过；官方sitemap同步脚本新增中英文文章。robots、搜索、机场两页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后文件哈希不变；16个机场公开外链为13个HTTP 200、3个403，403不代表停运。
- Search Console 最近可用完整日为12月22日；12月16—22日全站75展示、0点击、CTR 0%。查询表仅露出“ipc error”1展示，网页索引现值未取得，不推断新文需求量或收录；计划2027年1月1日和1月8日复看。
- `/root/fix_sitemap_lastmod.py` 的历史哈希状态过旧，预备一次更新216个旧页面，触发40页保护阈值并自动中止；未强制批量修改日期。后续调查状态文件，再逐页确认真实改动。

## 2026-12-24

- 上线[Windows 11 关闭 Clash Verge Rev 开机启动后仍自动打开](https://jiedianshouce.com/articles/clash-verge-rev-startup-disabled-still-launches-windows-11/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-startup-disabled-still-launches-windows-11/)。上游 #9064 为单用户报告，文章区分应用开关、Windows 启动项和 Run/RunOnce，不把托盘或更新警告当作已证实原因。深修[管理员自启后 TUN 短时断网旧文](https://jiedianshouce.com/articles/clash-verge-rev-windows-admin-startup-tun-disconnect/)：上游 #8762 已于12月10日关闭且未合并，保留原首次发布日期，并说明本站未独立复现。
- [24日免费节点](https://jiedianshouce.com/free-nodes/2026-12-24/)上线20份，覆盖15个已观察 IPv4 出口地区、9个公开来源。13个公开源可读、跨历史去重后2102个新端点；240份真实代理预筛、166份通过，100份双出口正式测试、92份双端请求与固定下载达标，91份通过首次地区核验。入选20份共400/400次 HTTPS 请求成功、40/40次262144字节固定下载成功。北京时间01:01:06—01:05:44短测、01:08:58—01:09:29地区核验。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 50/50个发布文件与线上字节一致、321个sitemap页面验收通过；robots、机场两页和搜索页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后文件哈希不变；16个机场公开外链为13个HTTP 200、3个403，403不代表停运。
- Search Console 最近可用完整日为12月20日；12月14—20日全站100展示、0点击。网页索引现值未取得，不推断新文已收录；计划12月31日和2027年1月7日复看。

## 2026-12-23

- 上线 [Fedora Clash Verge Rev RPM 更新后仍运行旧版](https://jiedianshouce.com/articles/clash-verge-rev-fedora-rpm-update-restarts-old-version/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-fedora-rpm-update-restarts-old-version/)；基于上游 #9004 单用户报告，区分下载安装、运行进程与受控重启，未把重装服务或重启单独写成已证实修复。深修[英文免费节点故障指南](https://jiedianshouce.com/en/articles/free-node-not-working/)，纠正直接 IP HTTPS、延迟测试及跨客户端判断，保留2026-11-21首次发布日期。
- [23日免费节点](https://jiedianshouce.com/free-nodes/2026-12-23/)上线20份，覆盖14个已观察 IPv4 出口地区、9个公开来源。13个公开源可读、跨历史去重后2193个新端点；240份真实代理预筛、180份通过，100份双出口正式测试、94份双端请求与固定下载达标，86份通过首次地区核验。入选20份共396/400次 HTTPS 请求成功、40/40次262144字节固定下载成功。北京时间02:03:08—02:07:34短测、02:10:49—02:11:22地区复核。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 51/51个发布文件与线上字节一致、319个sitemap页面验收通过；robots、机场两页和搜索页HTTP 200，最新YAML含20份。机场榜单与枫叶详情部署前后文件哈希不变；16个机场公开外链为13个HTTP 200、3个403，403不代表停运。
- Search Console 最近可用完整日为12月20日；12月14—20日全站100展示、0点击，英文免费节点故障页3展示、0点击、平均排名11.7。网页索引现值未取得，不推断新文已收录；计划12月30日和2027年1月6日复看。

## 2026-12-22

- 上线 [Clash Verge Rev 切换全局模式后 TUN 网卡消失](https://jiedianshouce.com/articles/clash-verge-rev-tun-adapter-disappears-after-mode-switch/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-tun-adapter-disappears-after-mode-switch/)；深修[英文 TUN 不工作指南](https://jiedianshouce.com/en/articles/clash-verge-rev-tun-not-working/)，重写诊断分层并修复旧文目录结构，保留2026-11-14首次发布日期。上游 #9025 是单台 Windows 设备一次报告；未确认竞争条件或新版修复。
- [22日免费节点](https://jiedianshouce.com/free-nodes/2026-12-22/)上线20份，覆盖20个已观察 IPv4 出口地区、9个公开来源。13个公开源可读，跨历史端点去重后2084个新候选；240份真实代理预筛、184份通过，100份双端正式测试、95份请求及固定下载达标。入选20份共399/400次 HTTPS 请求成功、40/40次262144字节固定下载成功。北京时间00:27:48—00:32:01短测，00:35:29—00:36:01按两家地理来源复核。未做目标客户端实机导入、IPv6地区或海豚测速，短测不保证当前可用。
- 51/51个发布文件逐字节匹配，323个 sitemap 页面验收通过；robots、机场两页和搜索页HTTP 200，最新YAML含20份。机场榜单和枫叶详情部署前后文件哈希不变，共享样式与脚本字节不变。16个机场公开外链为13个HTTP 200、3个403；403不代表停运。
- Search Console 最近可用完整日期至12月19日；12月13—19日英文 TUN 不工作页4展示、0点击、平均排名6.2。全站近期数据异常稀疏、网页索引现值未取得，不推断本批新文已收录。计划12月29日和2027年1月5日复看。

## 2026-12-21

- 上线 [Clash Verge Rev Netflix 解锁测试地区与出口不符](https://jiedianshouce.com/articles/clash-verge-rev-netflix-unlock-country-mismatch/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-netflix-unlock-country-mismatch/)，深修[英文节点地区选择指南](https://jiedianshouce.com/en/articles/choose-node-region/)。基于上游 #9032 与固定源码提交，区分 Fast.com CDN、代理出口和 Netflix 片库；单用户报告不代表普遍问题。旧文保留原 URL、标题和首次发布日期。
- [21日免费节点](https://jiedianshouce.com/free-nodes/2026-12-21/)上线20份，覆盖20个已观察 IPv4 出口地区、7个公开来源。13个公开源可读；跨历史端点去重后2624个新候选，240份真实代理预筛、154份通过，100份双端正式测试、94份请求和固定下载达标。入选20份合计399/400次 HTTPS 请求成功、40/40次262144字节固定下载成功。北京时间11:38:58—11:43:50短测，11:48:23—11:48:56按两家地理来源复核。未做目标客户端实机导入、IPv6地区或海豚测速；短测不保证当前可用。
- 51/51个生产文件逐字节匹配，320个 sitemap 页面验收通过；robots、机场两页和搜索页为HTTP 200，最新YAML含20份。机场榜单和枫叶详情部署前后文件哈希不变。16个机场公开外链为13个HTTP 200、3个403；403不代表停运。
- Search Console 11月23日至12月20日英文地区选择页98展示、0点击、平均排名10.5；近期日数据稀疏，网页索引现值未取得。本批新文不推断已收录。计划12月28日和2027年1月4日复看。

## 2026-12-19

- 上线 [Clash Verge Rev 关代理和 TUN 后流量计数仍增长](https://jiedianshouce.com/articles/clash-verge-rev-traffic-counter-proxy-tun-off/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-traffic-counter-proxy-tun-off/)，深修[远程配置 invalid YAML 英文指南](https://jiedianshouce.com/en/articles/clash-verge-rev-remote-profile-invalid-yaml/)。#9012 为单用户报告，没有机场后台扣量前后数据；旧文按 #2374/#471 分流格式、HTTP 与节点加载。
- [19日免费节点](https://jiedianshouce.com/free-nodes/2026-12-19/)上线20份、12个已观察 IPv4 出口地区、7个公开来源。13个公开源可读，跨历史端点去重后1680个新候选；240份真实代理预筛、125份通过，100份双端正式测试、79份请求及固定下载达标。入选20份共394/400次 HTTPS 请求成功、40/40次262144字节固定下载成功；北京时间01:09:55—01:17:33短测、01:20:32—01:21:03再次核对地区。短测不保证当前可用；未做客户端实机导入、IPv6地区或海豚测速。
- 机场16个公开外链为13个HTTP 200、3个403，403不推断停运。机场榜单与枫叶详情未改。Search Console 11月20日至12月17日英文 invalid YAML 页209展示、2点击、平均排名17.9；13日后日数据稀疏，网页索引现值未取得，不推断本批收录。计划12月26日及2027年1月2日复看。

## 2026-12-18

- 上线 [Clash Verge Rev listener 端口 invalid range 排查](https://jiedianshouce.com/articles/clash-verge-rev-listener-port-invalid-range/)及[英文同题页](https://jiedianshouce.com/en/articles/clash-verge-rev-listener-port-invalid-range/)；深修 [Hiddify Linux exit status 127](https://jiedianshouce.com/en/articles/hiddify-linux-tun-exit-status-127/)，区分上游 #2411/#2423 状态、127 含义与动态库错误。#8970 为单用户报告，未独立复现或推断正式版修复。
- [18日免费节点](https://jiedianshouce.com/free-nodes/2026-12-18/)上线20份、15个已观察 IPv4 出口地区、9个公开来源。13个公开源可读，跨历史端点去重后1168个新候选；240份真实代理预筛、180份通过，100份双端测试、91份请求及固定下载达标、86份首轮地区通过。入选20份共400/400次 HTTPS 请求与40/40次262144字节固定下载成功，北京时间00:20:52—00:26:15短测，00:30:29—00:31:03再次核对地区。只代表当时，未做客户端实机导入、IPv6地区或海豚测速。
- 52个发布文件线上响应与哈希一致，283个 sitemap 页面200、单H1、自canonical；robots、搜索及机场两页200。机场榜单与枫叶详情部署前后哈希不变，商业字段未改。
- Search Console 12月6—12日英文 Hiddify 127 页为153展示、0点击、平均排名14.93；13日后效果数据稀疏，索引现值未取得，不推断本批收录或排名变化。计划12月25日、1月1日复看。

## 2026-12-17 文章阅读与摘要调整

- [机场优惠风险核对](https://jiedianshouce.com/articles/airport-deals-risk-history/)及[英文同题页](https://jiedianshouce.com/en/articles/airport-deals-risk-history/)各新增四项页内目录，缩短并统一 meta、OG、Twitter 与结构化数据摘要。原有标题、H1、canonical、日期及枫叶入口未改；网站地图 lastmod 未提升。
- 两页线上 SEO 检查均 PASS，语言互指无重复或错配；390px 与 1366px 目录可点击且页面无横向溢出、坏图。中文页原有首屏 short-answer 缺失、英文页来源与边界提示缺失仍待内容深修。本轮没有新增转化入口：常规文章原有枫叶入口与事件脚本已覆盖。
- Search Console 近期查询和页面数据未取得，不据此推断排名或转化变化。后续按实际曝光和排名选择下一批页面，避免批量改标题或日期。

## 2026-12-17

- 上线 [v2rayN 中文 PPPoE 系统代理直连排查](https://jiedianshouce.com/articles/v2rayn-chinese-pppoe-system-proxy-direct/)与[英文同题页](https://jiedianshouce.com/en/articles/v2rayn-chinese-pppoe-system-proxy-direct/)，深修[连接成功但打不开网页](https://jiedianshouce.com/articles/v2rayn-connected-but-no-internet/)：补分层表、中文拨号分支和 FAQ 事实边界。#10836 为上游单设备报告，不推断所有版本已修复。
- [17日免费节点](https://jiedianshouce.com/free-nodes/2026-12-17/)上线20份，15个已核验 IPv4 出口地区、8个入选公开来源。13个源可读；跨1759个历史及已测端点去重后842个新候选，240份真实代理预筛、100份通过，86份双端请求和固定下载达标，83份通过首次地区核验。入选20份共399/400次 HTTPS 请求成功、40/40次262144字节固定下载成功；北京时间00:31:55–00:39:08首次短测，00:41:55–00:42:28核对入选出口地区。未重复代理复测，不保证此刻或长期可用。
- 中英故障索引、工具页、中文相邻文章、首页、文章库、节点入口、归档、RSS、搜索和每日记录同步。F190最终实际稿审查PASS、无必修项；48/48发布文件线上HTTPS 200且哈希一致，281/281个sitemap页面200、单H1、自canonical，390px及1366px共30组预览检查通过。17日免费节点日期归档不在sitemap。机场总榜和枫叶详情部署前后哈希一致。
- 机场18个公开入口为15个HTTP 200、3个403；价格、流量、评级、85折和排序未改。当前 Search Console 查询、页面及索引编制现值未取得；历史导出不能证明本批收录或展示，拟12月24日和31日观察。

## 2026-12-16 枫叶机场入口补齐

- 经用户审阅 9 页逐项差异并明确确认后，给 [IPLC/IEPL 机场对比](https://jiedianshouce.com/airports/iplc-iepl/)表新增首行枫叶机场，保留约 ¥5/月、45GB/月和约 ¥0.111/GB 基线；枫叶名称直达原有 85 折入口。随后按用户反馈移除表内“置顶推广”，将枫叶名称改为醒目的暖黄色链接。没有把专线营销描述写成特定运营商 IPLC/IEPL 合同证明。
- [机场总榜](https://jiedianshouce.com/airports/)仍以枫叶专属卡片置顶且不参与普通排序；卡片标题现在也能点击 85 折入口。7 篇机场选购、套餐、线路、AI 用途和晚高峰文章在正文前段新增枫叶入口，后续把生硬的“推广入口”字样改为“85折入口”。链接保留 `sponsored` 属性，价格、流量、评级、其他商家顺序及核心页面标题未改。
- 9 页线上 HTTP 200、单 H1、自 canonical、SEO 检查 PASS；390px 与 1366px 无横向溢出，IPLC/IEPL 表首行和总榜枫叶卡片已截图检查。`hreflang_watch.py` 为 212 OK、0 重复、0 错配。IndexNow 定向提交 9 页，4 个接口均返回 200。原有旧文章少量可见日期/首屏格式警告保留，未冒充本次新问题。
- 同步修正 SEO 检查器对合法 `BlogPosting` 结构化数据的误报，并给所改的旧文章补缺失的 Twitter 卡片标记。服务器原文件备份于 `/root/backups/2026-12-16-maple-entry/`。

## 2026-12-16 SEO 规范补齐

- 按用户提供的 SEO 内容维护规范，为当日 [v2rayN 更新成功仍旧版](https://jiedianshouce.com/articles/v2rayn-update-success-version-unchanged/) 补齐 [英文同题页](https://jiedianshouce.com/en/articles/v2rayn-update-success-version-unchanged/)；两页同 slug，双语与 x-default 互指，来源和适用范围按上游单用户报告表述。英文页实际补齐于北京时间 12 月 16 日下午，不追溯为原批次已完成。
- 新文接入中英故障索引、客户端工具页及中文相邻旧文。修正服务器 sitemap 生成脚本，永久排除 `/free-nodes/YYYY-MM-DD/` 日期归档，保留归档页可访问。同步每日发布清单。
- 两页 SEO 检查 PASS、hreflang 巡检无重复或错配；线上 8 个关键入口 HTTP 200、各一个 H1；sitemap 278 条且免费节点日期页为 0。IndexNow 定向提交 8 个页面，4 个接口返回 200。
- 服务器 GSC 服务账号文件可读取历史效果数据，12 月 16 日缓存的 28 日窗口最多覆盖到 12 月 15 日；尚无这篇新文的收录和表现结论。索引编制现值未核对，不能由 sitemap 推断。

本文件记录节点手册的实质内容更新。搜索排名变化、尚未完成的准备稿和没有证据支持的计划不写入更新记录。

## 2026-12-16

- 上线 [v2rayN 更新提示成功但重启仍旧版](https://jiedianshouce.com/articles/v2rayn-update-success-version-unchanged/)，深修 [客户端自更新 403 指南](https://jiedianshouce.com/articles/v2rayn-8-update-403-forbidden/)。#10856 是 Windows 11 x64、8.0.4 升 8.0.5 的单用户报告；#10855 已关闭、未合并，本站未独立复现。
- [12月16日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-16/)上线20份，19个已核验 IPv4 出口地区、7个公开来源。13个公开源可读；跨1519个历史及已测端点去重后781个新候选，240份预筛、91份通过，65份双端请求与固定下载达标，63份通过首次地区筛查。入选20份共398/400次 HTTPS 请求成功、40/40次固定文件下载成功；短测为北京时间00:12:36–00:20:23，入选出口地区复核为00:22:48–00:23:21。没有发布前重复测速，不保证此刻或长期可用。
- 同步首页、免费节点总页与归档、文章库、故障专题、站内搜索、RSS、sitemap、固定订阅和每日记录。F190 最终审查 PASS、无必修项；本地内链、结构化数据、390px和1366px布局检查通过。线上验收结果见 work16 发布报告。
- 16日复查机场17个公开入口：14个200、3个403；15张卡和枫叶商业展示不在发布包内，部署前后哈希一致。Search Console 效果与索引报表跳 Google 登录，查询、展示、点击、CTR、平均排名与索引数未知，拟12月23日和30日复核。

## 2026-12-15

- 上线 [v2rayN UWP 回环工具缺失专项](https://jiedianshouce.com/articles/v2rayn-uwp-loopback-tool-missing/)，深修 [局域网共享代理指南](https://jiedianshouce.com/articles/v2rayn-lan-access/)。13 日备稿未上线，14 日无更新，本日将该故障主题复核后上线。上游 #10824 是 8.0.3 预发布版的单用户报告；8.0.5 标签包含 PR #10823 修复提交，Windows 安装包文件清单本站未拆解核对。
- [12 月 15 日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-15/)上线20份、15个已核验IPv4出口地区、9个来源。13个公开源可读，跨1039个线上历史端点及13日已测240个候选去重，得到890个新候选；240个真实代理预筛、88个通过，68个双端请求与固定下载达标、61个通过首轮地区核验。入选20份共397/400次HTTPS请求成功、40/40次262144字节固定下载成功。北京时间00:08:09–00:14:34短测、00:18:15–00:18:55重核24个已观察IPv4出口；发布前未重新测速，不能保证发布时或长期可用。
- 首页、节点总页、归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日记录同步；补回线上 sitemap 遗漏的16个已有历史日期页并保留原 lastmod。F190审查最终实际HTML及证据为PASS、无本批必修项；43/43发布文件公开HTTPS 200且哈希匹配、291/291个sitemap页面200且单H1和自canonical，390px及1366px关键页无溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器哈希不变；17个公开入口为14个200、3个403，商业字段无新原文。Search Console本期索引、查询、展示、点击、CTR和排名未知，拟12月22日和29日按目标查询与唯一主页面观察。

## 2026-12-12

- 上线 [v2rayN 更新全部订阅报无有效订阅专项](https://jiedianshouce.com/articles/v2rayn-update-all-no-valid-subscription/)，深修 [订阅更新失败总指南](https://jiedianshouce.com/articles/subscription-update-errors/)；上游 #10822 是单用户报告，8.0.4 标签源码支持提示触发位置，尚不能确认个案最终根因或版本影响范围。
- [12月12日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-12/)上线20份，覆盖11个已核验IPv4出口地区、8个入选公开来源。12个公开源可读，跨1019个历史端点去重得880个新候选；240份预筛、86份通过，67份双端请求及固定下载达标，59份通过首轮IPv4地区筛查。入选20份共397/400次HTTPS请求成功、40/40次262144字节固定下载成功。北京时间01:00:47–01:05:40短测、01:07:59–01:08:26重核地区；发布前未重新测速，不保证发布时或长期可用，IPv6地区未核验。
- 首页、免费节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日记录同步。F190最终审查PASS、0问题；43/43发布文件公开HTTPS 200且逐字节哈希匹配，288/288个sitemap页面200、单H1、自canonical。390px与1366px关键页无溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器哈希未变；准备时17个公开入口14个200、3个403，商业字段无新原文。Search Console本期索引、查询与展示未知；拟12月19日和26日观察。

## 2026-12-11

- 上线 [v2rayN Geo 更新提示成功但文件未变专项](https://jiedianshouce.com/articles/v2rayn-geo-update-success-file-unchanged/)，深修 [geosite.dat 缺失或 EOF 指南](https://jiedianshouce.com/articles/v2rayn-geosite-dat-missing/)；上游 #10808 为限定报告，总体成功提示不能代替逐文件核对。
- [12月11日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-11/)上线20份，覆盖12个已核验IPv4出口地区、7个入选公开来源。13个来源可读，跨999个历史端点去重得1083个新候选；240份预筛、77份通过，57份双端请求及固定下载达标，56份通过IPv4地区筛查。入选20份共399/400次HTTPS请求成功、40/40次262144字节固定下载成功。北京时间01:35:49–01:40:59短测、01:43:09–01:43:37重核地区；发布前未重新测速，不保证发布时或长期可用，IPv6地区未核验。
- 首页、免费节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日记录同步。F190最终审查PASS、0问题；43/43发布文件公开HTTPS 200且逐字节哈希匹配，287/287个sitemap页面200、单H1、自canonical。390px与1366px关键页无横向溢出或坏图，手机节点选择窗口和站内搜索正常。
- 机场榜单与枫叶详情部署前后服务器哈希未变；准备时17个公开入口14个200、3个403，商业字段无新原文。Search Console本期索引、查询与展示未知；拟12月18日和25日观察。

## 2026-12-10

- 上线 [Clash Verge Rev 节点测速 Timeout 与控制器错误专项](https://jiedianshouce.com/articles/clash-verge-rev-node-delay-timeout-controller-error/)，深修 [免费节点失效指南](https://jiedianshouce.com/articles/free-node-not-working/)；上游 #8828 为限定复现，两份修复 PR 在准备时仍开放，不能推断所有 Timeout 都是控制器404。
- [12月10日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-10/)上线20份，覆盖15个已核验IPv4出口地区、8个入选公开来源。13个公开来源可读，跨979个历史端点去重得1192个新候选；240份预筛、97份通过，64份双端请求及固定下载达标，56份通过已观察IPv4地区筛查。入选20份共399/400次HTTPS请求成功、40/40次262144字节固定下载成功。北京时间01:13:31至01:23:00短测、01:25:10至01:25:37核验地区；按用户此前要求发布前未重新测速，不保证发布时或持续可用，IPv6地区未核验。
- 首页、免费节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅及每日记录同步。F190最终审查PASS、0问题。43/43个文件公开HTTPS 200且逐字节哈希匹配，285/285个sitemap页面200、单H1、自canonical；390px和1366px关键页无溢出或坏图，手机节点选择弹窗与站内搜索正常。
- 机场榜单与枫叶详情部署前后服务器哈希未变；准备时17个公开入口14个200、3个403，商业字段无新原文。Search Console当前查询、页面、索引和展示未知；拟12月17日、24日观察。枫叶推广卡片继续搁置。

## 2026-12-09

- 上线 [Clash Verge Rev 校园网拨号 TUN Fake-IP 路由专项](https://jiedianshouce.com/articles/clash-verge-rev-campus-dialup-tun-fake-ip-route/)；上游 #8856 是单用户报告，根因未确认。深修 [TUN 无法上网总排查](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)，修正直连恢复、默认路由与节点有效之间的过度归因。
- [12月9日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-09/)上线20份，覆盖14个已观察IPv4出口地区、9个入选公开来源。13个来源可读，跨959个历史端点去重后1071个新候选；240份预筛、78份通过，50份双出口请求和固定下载达标，48份通过两家地区来源核验。入选20份共400次HTTPS请求，396次成功；40次固定262144字节下载成功。北京时间01:42:30至01:50:37短测、01:52:46至01:53:18复核地区；未重新测速，不保证发布时或持续可用，IPv6地区未核验。
- 首页、节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅及每日记录同步。同步时补回11月30日两个仍有效的旧日期页URL，保留原lastmod。43/43个发布文件公开HTTPS 200且逐字节匹配，281/281个sitemap页面200、单H1、自canonical；390px和1366px关键页面无横向溢出或坏图，手机节点选择弹窗和站内搜索正常。
- 机场榜单与枫叶详情服务器文件哈希未变；17个公开入口14个200、3个403，无新商业字段证据。F190对最终准备文件审查PASS，无遗留问题。Search Console当期查询、页面、索引和展示未知；拟12月16日、23日复看。枫叶推广卡片按用户要求搁置。

## 2026-12-08

- 上线 [Clash Verge Rev 订阅流量显示 0.00B 专项](https://jiedianshouce.com/articles/clash-verge-rev-subscription-usage-zero-decimal-header/)，依据上游 #8850、固定提交的解析源码与公开 Release；问题单是单用户报告，开发分支有修订不等于正式版已修复。深修 [订阅导入指南](https://jiedianshouce.com/articles/clash-v2rayn-subscription-import/)，增加显示归零与真正导入失败的对照、响应头核对及脱敏步骤。
- [12月8日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-08/)上线20份，覆盖15个已核验IPv4出口地区、9个公开来源。13个来源可读，跨939个历史端点去重得1213个新候选；240份预筛、79份通过，52份双出口请求与固定下载达标，51份通过两家地区来源核验。入选20份共400次HTTPS请求，397次成功，40次固定下载成功。北京时间01:38至01:45短测、01:48至01:49核验地区；未重跑代理测试，不保证此刻持续可用，IPv6地区未核验。
- 首页、节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日记录同步；节点选择弹窗改为当日20份并修复手机端边距。43个发布文件公开HTTPS 200且逐字节匹配。部署后旧SEO定时任务两次改写审核版页面，其中一次插入未经验证的“真实客户端复现”断言；已恢复审核版，并将旧任务配置移至服务器备份路径，暂停后续自动覆盖。278/278个sitemap页面200、单H1、自canonical，补回11月26日至29日八个仍有效旧日期页并保留原lastmod；另修正旧脚本造成的未改页面批量日期漂移。390px与1366px关键页面无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器文件哈希相同；准备时17个公开入口14个200、3个403，无可据以修改商业展示的新证据。F190对实际内容审查PASS，无必修项。Search Console当期查询、页面、索引及展示未知；拟12月15日、22日核对。

## 2026-12-07

- 上线 [v2rayN macOS 局域网订阅 No route to host 专项](https://jiedianshouce.com/articles/v2rayn-macos-lan-subscription-no-route-to-host/)，依据上游 #10780、Apple 本地网络用途说明与官方打包脚本；上游报告为单用户案例，权限根因未获确认。深修 [连接成功却打不开网页检查表](https://jiedianshouce.com/articles/connection-checklist/)，加入四次对照、脱敏记录和订阅获取失败分流。
- [12月7日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-07/)上线20份，覆盖6个已核验 IPv4 出口地区、8个公开来源。13个来源可读，跨919个历史端点去重得1130个新候选；240份真实代理预筛、79份通过，43份双出口请求与固定下载达标。从中选20份，其18个不同的已观察 IPv4 出口经两家地区来源一致核验。北京时间02:08至02:14短测、02:17重核地区；上线前未重新测速，不保证此刻可用，IPv6地区未核验。
- 首页、节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日记录同步。43/43个发布文件公开HTTPS 200且逐字节哈希匹配；275/275个sitemap页面200、单H1、自canonical，补回11月26日至28日六个仍有效的旧日期页并保留原lastmod。线上390px与1366px关键页面无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器文件哈希相同；17个公开入口为14个200、3个403，无可据以修改商业展示的新证据。F190对实际三份HTML最终审查PASS、问题清单为空。Search Console当期报表跳登录，索引、展示、点击及排名未知；拟12月14日、21日核对。

## 2026-12-06

- 上线[v2rayN 8.0.x 自更新 403 专项](https://jiedianshouce.com/articles/v2rayn-8-update-403-forbidden/)，依据上游 #10771 与官方版本记录，区分客户端自更新、订阅更新和 Core 启动；根因与维护者建议的结果没有公开验证。深修[订阅更新错误指南](https://jiedianshouce.com/articles/subscription-update-errors/)，保留原页面主意图并加入分流与回链。
- [12月6日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-06/)上线20份、10个已核验 IPv4 出口地区、6个入选来源。13个公开源可读，跨899个可读取历史端点去重后得到1007个新候选；240份预筛、65份通过，47份双出口请求与固定下载达标，45份已观察IPv4出口经两家地区来源核验一致。北京时间01:10至01:15短测，01:16至01:17重核入选IPv4出口地区；不保证此刻可用，部分IPv6出口地区未核验。
- 首页、免费节点总页与归档、文章库、专题、搜索、RSS、sitemap、固定订阅和每日记录同步。43/43文件公开HTTPS 200且逐字节哈希匹配；修正遗漏的11月27日两条旧URL后，272/272个sitemap页面200、单H1、自canonical。线上390px和1366px关键页面无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器文件哈希相同；17个公开入口14个200、3个403，无可据以修改商业展示的新证据。F190实际HTML最终审查PASS、问题清单为空。Search Console当期报告跳登录，收录、展示、点击及排名未知；拟12月13日和20日核对。

## 2026-12-05

- 上线[Clash Verge Rev DACL 启动错误专项](https://jiedianshouce.com/articles/clash-verge-rev-singleton-dacl-not-protected/)，依据上游开放 #8823 和尚未合并 PR #8832，按精确错误分流；本站未复现，不称稳定版已修复。深修[已有实例唤起旧文](https://jiedianshouce.com/articles/clash-verge-rev-windows-another-instance-starting/)，保留原主意图并加入 DACL 对照与回链。
- [12月5日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-05/)上线20份、12个已核验 IPv4 出口地区、8个入选公开来源。13个来源HTTP 200；相对879个可读取历史端点去重得到1101个新候选，240份真实代理请求预筛、79份通过；59份双出口请求与固定下载达标，56份所有已观察 IPv4 出口经两家地区来源一致核验。北京时间00:49:04至00:57:01短测，01:00:15至01:00:43重核入选出口地区。短测不保证此刻或长期可用，部分 IPv6 出口地区未核验。
- 首页、免费节点总页与归档、文章库、专题、搜索、RSS、sitemap、固定订阅和每日更新页同步；移除两处误用的“真实客户端复现”模板说明。37/37个发布文件公开HTTPS 200且逐字节哈希匹配；总包与固定订阅均含20份，sitemap为269个不重复URL，269/269页面200、单H1、自canonical。线上390px与1366px关键页面无横向溢出或坏图。恢复11月26日两个仍可访问页面的sitemap URL，保留原lastmod。
- 机场榜单与枫叶详情部署前后服务器哈希相同；17个公开入口14个200、3个403，无新商业字段原文。F190最终实际HTML独立审查PASS、问题清单为空。Search Console当期报告仍跳登录，新页收录、展示、点击和排名未知；拟12月12日和19日观察。

## 2026-12-04

- 上线[Clash Verge Rev 节点域名解析为空专项](https://jiedianshouce.com/articles/clash-verge-rev-node-dns-couldnt-find-ip/)，依据上游开放 #8821 和 Mihomo DNS 文档；上游是限定环境中的用户报告，本站未复现。深修[DNS 解析故障旧文](https://jiedianshouce.com/articles/proxy-dns-failure/)，增加节点服务器域名空 A 结果的分流、判断表与回链，保留旧页主意图。
- [12月4日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-04/)上线20份、10个已核验 IPv4 出口地区、8个入选公开来源。13个来源HTTP 200；相对可读取的859个历史端点去重后1111个新候选，240份真实代理请求预筛、74份通过；56份双出口请求与固定下载达标，55份所有已观察 IPv4 出口经两家地区来源一致核验。北京时间02:49:01至02:53:52短测，03:04:19至03:04:45重核入选出口地区。短测不保证此刻或长期可用，部分 IPv6 出口地区未核验。
- 首页、免费节点总页与归档、文章库、专题、搜索、RSS、sitemap、固定订阅和每日更新页同步。37/37个发布文件公开HTTPS 200且逐字节哈希匹配；总包与固定订阅均含20份，sitemap为266个不重复URL，266/266页面200、单H1、自canonical。线上390px与1366px无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器哈希相同；17个公开入口14个200、3个403，无新商业字段原文。F190最终实际HTML独立审查PASS、问题清单为空。Search Console当期报告仍跳登录，新页收录、展示、点击和排名未知；拟12月11日和18日观察。

## 2026-12-03

- 上线 [Clash Verge Rev IPv6配置覆盖与DIRECT无路由专项](https://jiedianshouce.com/articles/clash-verge-rev-ipv6-false-overridden-direct-no-route/)，依据上游开放#8816、客户端源码及Mihomo文档；上游是单个用户报告，本站未复现。深修[DNS解析故障旧文](https://jiedianshouce.com/articles/proxy-dns-failure/)，补“已解析却在DIRECT IPv6连接阶段无路由”分流，保留旧页主意图、目录与FAQ锚点。
- [12月3日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-03/)上线20份、12个已核验IPv4出口地区、10个公开来源。13个来源HTTP 200；跨历史去重后1232个新候选，240份真实代理请求预筛、82份通过；64份双出口各至少9/10请求与固定下载达标、62份已观察IPv4出口由两家地区来源核验一致。北京时间00:37:34至00:42:50短测，00:58:26至00:59:07重核入选IPv4出口；部分IPv6出口地区未核验。按用户要求上线前未再复测，不保证此刻可用。
- 首页、免费节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅及每日更新页同步。37/37发布文件公开HTTPS 200且逐字节哈希匹配；总包与固定订阅均含20份，sitemap为265个不重复URL，265/265页面200、单H1、自canonical。线上390px与1366px无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器文件哈希相同；17个公开入口14个200、3个403，无新商业字段原文。F190最终实际HTML独立审查PASS、问题清单为空。Search Console当期报告仍跳登录，新页收录、展示、点击及排名未知；拟12月10日和17日观察。

## 2026-12-02

- 上线 [Clash Verge Rev Windows 启动报 `C:\Windows\Temp` 路径错误专项](https://jiedianshouce.com/articles/clash-verge-rev-windows-temp-missing-startup/)，依据上游开放 #8796 与 Microsoft 临时路径文档；上游是单个用户报告，本站未复现，不称创建目录为通用修复。全文深修 [安装服务失败旧文](https://jiedianshouce.com/articles/clash-verge-rev-service-install-failed/)，清理错误归因与冲突FAQ，补官方 v2.5.7 有限范围修复历史。
- [12月2日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-02/)上线20份、12个出口地区、9个入选公开来源。13个来源可访问；跨历史端点去重记录1216个新候选，240份真实代理请求预筛、97份通过；82份双端请求与固定下载达标，81份两家地区来源一致，从中选20份。北京时间01:17:36至01:22:42短测，01:25:21至01:25:49再核对地区；按用户要求上线前未重跑代理测试，短测不保证此刻或长期可用。
- 首页、免费节点总页与归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅和每日更新页同步。37个发布文件公开HTTPS均为200且逐字节哈希匹配；总包及固定订阅均含20份，sitemap为264个不重复URL。线上390px和1366px预览无横向溢出或坏图。
- 机场榜单与枫叶详情部署前后服务器文件哈希相同；17个公开入口14个200、3个403，商业字段无新原文。F190对最终三份实际HTML给出PASS、问题清单为空。Search Console当期报表仍跳登录，本批收录、展示、点击及排名未知；拟12月9日和16日按唯一主页面观察。

## 2026-12-01

- 上线 [Clash Verge Rev Windows 任务栏实例唤醒错误专项](https://jiedianshouce.com/articles/clash-verge-rev-windows-another-instance-starting/)，依据上游开放 #8778，未声称本站实机复现或已有正式修复。深修 [系统代理开启后无法上网](https://jiedianshouce.com/articles/clash-verge-rev-system-proxy-no-internet/)，补充任务栏、托盘和网页连接三路分流，保留旧文主意图。
- [12月1日免费节点批次](https://jiedianshouce.com/free-nodes/2026-12-01/)上线20份、8个出口地区、6个入选公开来源。13个公开来源可访问；跨历史去重得到1158个新端点，240份真实代理请求预筛、88份通过；58份双端请求与固定下载达标，57份两家地区来源一致，从中选20份。北京时间01:03:09至01:09:43短测，01:13:38至01:14:06再核对地区。上线前未重跑代理测试；短测不保证此刻或长期可用。
- 首页、免费节点总页与归档、文章库、故障专题、站内搜索、RSS、sitemap、固定订阅和每日更新记录同步。37个发布文件公开HTTPS均为200且逐字节哈希匹配；总包和固定订阅均为20份，sitemap为263个不重复URL。新旧文及日期页的站内链接无4xx，robots、搜索、机场总页和枫叶详情返回200。
- 机场榜单和枫叶详情在部署前后哈希相同；准备阶段17个公开入口为14个200、3个403，商业字段无新原文，价格、评级和优惠均未改。F190对最终实际HTML给出PASS。Search Console当期查询、页面和索引报表未取得，本批收录、展示、点击与排名未知；约12月8日和15日按唯一主页面观察。

## 2026-11-30

- 上线 [v2rayN macOS 睡眠唤醒后 SIGABRT 崩溃专项](https://jiedianshouce.com/articles/v2rayn-macos-sleep-wake-sigabrt/)，依据上游开放 #10714 和未合并 PR #10717，未声称本站复现或正式修复。深修 [Core 启动失败总页](https://jiedianshouce.com/articles/v2rayn-core-start-failed/)，增加应用进程崩溃分流并收窄过强判断。
- [30号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-30/)上线20份、10个出口地区、9个入选公开来源。1214个跨历史去重新端点中240份真实代理请求预筛、97份通过；75份双端请求及固定下载达标，74份两家地区来源一致，从中选20份。北京时间02:54:31至02:59:56短测，03:01:57至03:02:25核对所选出口地区。按用户要求，上线前未再次复测；短测不保证此刻或长期可用。
- 首页、免费节点总页与归档、文章库、故障专题、站内搜索、RSS、sitemap、固定订阅和每日更新记录同步。37个发布文件均为公开HTTPS 200；最终34个逐字节哈希匹配，首页、免费节点总页和故障专题3页的`hreflang`属性顺序被服务器改写，规范化HTML与发布包相同。总包与固定订阅均为20份，sitemap为261个不重复URL。上线验收时两个订阅转换工具页缺统计标签，另行补齐；全站261/261个sitemap页面均返回200并加载一次GoatCounter。新旧文及日期页在390px和1366px视口无横向溢出或坏图。
- 17个机场公开入口在准备阶段为14个200、3个403，没有新商业字段证据；机场榜单、枫叶位置、价格、评级及优惠未改。F190对最终三份实际HTML返回PASS。Search Console当期查询和索引报表不可得，新页收录、展示、点击与排名未知；约12月7日和14日按唯一主页面观察。

## 2026-11-29

- 上线 [Clash Verge Rev 管理员自启后 TUN 短时断网专项](https://jiedianshouce.com/articles/clash-verge-rev-windows-admin-startup-tun-disconnect/)，依据上游 #8761 和未合并的 #8762，未声称本站实机复现或已有正式修复。深修 [通用 TUN 排查文](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)，增加该特定场景的判断与分流入口。
- [29 号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-29/)上线 20 份、16 个出口地区、8 个公开来源。1173 个跨历史新端点中 240 份进入真实代理请求预筛，100 份通过；77 份双出口请求及固定下载达标，76 份两家地区来源一致，从中选 20 份。所选配置北京时间 04:57:01 至 05:02:21 完成两端各 10 次 HTTPS 请求及固定下载，05:09:22 至 05:09:49 完成地区复核。短测不保证此刻或长期可用；本次上线按用户要求未再做节点复测。
- 首页、免费节点总页与归档、文章库、故障专题、站内搜索、RSS、sitemap、固定订阅和每日更新记录同步。37 个发布文件公开 HTTPS 200、哈希匹配；总包与固定订阅均为 20 份，sitemap 为 261 个不重复 URL。验收时 4 页的 hreflang 属性顺序曾被后续任务重排，已恢复发布稿原字节并复核 37/37。新旧文及日期页站内链接无 4xx；机器人规则、搜索和机场入口均 200。移动端沿用发布前 390px 预览核对的无横向溢出版本，线上未单独截屏。
- 17 个机场公开入口准备阶段为 14 个 200、3 个 403，无新商业字段证据；机场榜单、枫叶位置、价格、评级和优惠均未改。F190 对最终三份实际 HTML 给出 PASS。Search Console 29 日查询、页面和索引报告不可得，新页收录、展示、点击及排名未知；约 12 月 6 日、13 日按唯一主页面观察。

## 2026-11-28

- 枫叶详情页恢复两张原有客户客户端截图（Clash Verge、Shadowrocket），移除顶部生硬的“证据边界”大表和重复说明，改写套餐与横向对比文字。随后按反馈去掉截图的米色卡片、边框和阴影，桌面按原比例同高排列，手机上下排列。截图标为历史客户材料，不作为当期独立测速；价格、H1、canonical、官方入口、榜单排序与评级未改。页面和两张图片公开 HTTPS 200，线上 HTML 哈希与发布稿一致，390px 手机无横向溢出。
- 上线后修复机场榜单枫叶位塌列：保留醒目的黄色背景，改为与普通榜单协调的紧凑卡片；底部使用站点提供的六句广告优势，保留官网、频道、85折入口、价格与S+评级。文章库恢复分类在日更摘要前，更新记录恢复标题在日期条目前，并修正28日记录页误写的“26日”导语。5个修复文件公开HTTPS 200且哈希匹配；线上桌面和390px手机实图无横向溢出。广告文案不代表本站独立性能测试。
- 上线 [Clash Verge Rev 配置校验进程卡住专项](https://jiedianshouce.com/articles/clash-verge-rev-config-validation-process-stuck/)，依据上游 #8752 的开放用户报告区分获取、解析和校验阶段；深修 [订阅更新失败旧文](https://jiedianshouce.com/articles/subscription-update-errors/)。没有本站实机复现或官方通用修复结论。
- [28号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-28/)上线20份、14地区。684份跨历史端点去重候选中56份通过真实HTTPS代理请求预筛；排除12份要求跳过证书校验的配置，44份完成两公网出口各10次请求与固定262144字节下载，31份两端请求与下载通过，28份再通过双来源地区核验，从中选20份。北京时间02:23:02至02:26:41短测，地区核验至02:28:27；15/20来自同一公开仓库，不保证此刻或长期可用。
- 枫叶详情页增加官网、官方频道与客服入口，评级榜枫叶推广位增加官网与频道，节点罗盘结果卡增加官网或标明渠道属性的公开入口。官网地址取自公开 Telegram 频道；15家榜单卡片、顺序、枫叶价格、评级与85折入口未改。16个机场公开入口为13个200、3个403，无新结算证据。
- 新文、旧文、20份单文件、总包、固定订阅、搜索、RSS、sitemap与每日更新记录同步。44个发布文件公开HTTPS均200且哈希匹配；总包与固定订阅配置一致，sitemap为260个不重复URL。390px线上移动视口无横向溢出。
- 28日 Search Console 直连跳登录；最近存档完整周仍为11月13至19日318展示、6点击，11月16日索引报告168已收录、444未收录且含非文章URL。28日页面收录、展示和精确查询未知，约12月5日与12日复看。F190准备稿 reviewer 为REJECT，未把它记为通过。

## 2026-11-27

- 免费节点总页将固定订阅区压缩为地址、复制、下载和导入教程入口；格式与来源说明移至27号批次下载区之后折叠展示，当前批次提前到历史复查之前，并修正页首过期的25号测试时间。仅修改 `/free-nodes/` 页面；桌面与390px移动视口核对无横向溢出，线上页面哈希匹配，节点 YAML 未变。
- 上线 [Clash Verge Rev 手改内部配置后代理组不显示专项](https://jiedianshouce.com/articles/clash-verge-rev-manual-config-proxy-groups-not-showing/)，按 GUI 活动配置、内核请求和空状态分诊；上游 #8737 是开放报告，不把 v2.5.10 源码线索称为通用根因或修复。深修 [免费节点导入指南](https://jiedianshouce.com/articles/free-nodes-import-clash-verge-rev/)，补固定订阅、激活、真实出口验证、错误分流和恢复步骤。
- [27号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-27/)上线20份、14地区。727个跨历史端点去重候选中131份通过单次真实HTTPS代理请求预筛；54份完成双出口完整测试，25份通过两端各10次请求、固定262144字节下载及两家地区来源核验，选20份。请求测试为北京时间01:45:35至01:52:07，地区核验01:52:47至01:53:25；不保证当前或长期可用，未做目标客户端实机导入或海豚测速。
- 新文、旧指南、首页、节点总页及归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅、每日更新记录同步。38个发布文件公开HTTPS均200且哈希匹配；上线后单独修正首页的26号旧入口并复核线上哈希。27号总包和固定订阅均含20份配置，sitemap 259条无重复。机场榜单未进入发布包，16个公开入口13个200、3个403，商业字段未改。F190对准备稿返回REJECT，不能称最终HTML独立PASS。
- Search Console授权报表不可得；最近存档完整7日仍为11月13至19日318展示、6点击。27号新页收录、展示和精确查询未知，约12月4日及11日核对。

## 2026-11-26

- 上线 [v2rayN Scoop `current` 路径下 Xray 配置报错专项](https://jiedianshouce.com/articles/v2rayn-scoop-current-xray-config-path-not-found/)：依据 v2rayN #10446、Xray #7239 和修复 PR #7255，限定版本、路径与日志组合。深修 [Core 启动失败总页](https://jiedianshouce.com/articles/v2rayn-core-start-failed/)，补路径分流及条件判断。发布后修正新文继承模板的面包屑、结构化数据和相关链接。
- [26号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-26/)发布20份、15地区。1,061个跨历史去重候选中67份真实代理请求预筛通过；最终54份测试、31份完整通过，从中选20份。北京时间02:09:58至02:16:11按双出口各10次HTTPS请求、固定下载和两家地区来源核验；短测不保证此刻或长期可用，未做海豚或目标客户端实机导入。11月4日旧29份本次19份请求与下载通过、10份未过，地区未重核，逐条状态已补历史页。
- 首页、节点总页和归档、文章库、故障专题、搜索、RSS、sitemap、固定订阅及每日记录同步。40个发布文件中28个为新文件；公开HTTPS逐文件哈希验收通过，日期页与固定订阅均为20份。机场15张卡片、枫叶位置及商业展示未进入发布包。F190 reviewer拒绝其writer生成的审计替代稿，不能称最终HTML获得独立PASS。
- Search Console授权报表未取得；最近存档完整7日仍为11月13至19日318展示、6点击。26号新页收录、展示和精确查询未知，约12月3日及10日复看。

## 2026-11-25

- 上线 [Clash Verge Rev Windows 切换订阅后持续转圈专项](https://jiedianshouce.com/articles/clash-verge-rev-windows-profile-switch-stuck-after-leaving-page/)：依据官方仓库开放问题单 #8730 的单例报告，按点击顺序、最终生效配置与日志分流；不宣称通用根因或正式修复。深修 [订阅卡片 socket 权限错误旧文](https://jiedianshouce.com/articles/clash-verge-rev-cannot-select-profile-socket-error/)，明确 HNS 步骤只对应特定错误原文。
- 首页原有“21号节点”说明与“20号记录”链接不一致，先统一指向24号；随后发布[25号免费节点批次](https://jiedianshouce.com/free-nodes/2026-11-25/)并同步首页、节点总页与归档、文章库、站内搜索、RSS、sitemap、固定订阅及每日记录。机场榜单未改。
- 25号从14个公开源取得676个跨历史端点去重候选，54份通过单次真实HTTPS代理请求预筛，48份进入双出口完整测试，35份通过两端各10次真实HTTPS请求和262144字节固定下载，30份通过两家IP地区来源一致核验；从中发布20份不同端点配置，覆盖20个出口国家、来自5个公开源。测试时间为北京时间04:16:42至04:20:58，地区核验04:21:16至04:22:15。请求失败率不作丢包率，未做海豚或目标客户端实机测试，短测不保证此刻或长期可用。
- 节点增量发布35个文件，其中25个为新文件；远端文件哈希与发布清单一致，线上日期页、总包、固定订阅、3个证据文件及20个单文件可访问。固定订阅与总包SHA-256均为`9c74fe9a86bd7317e29034d3c0d4be195db025bcc92e6609fb88d27dcc3ea42f`。
- 11个线上文件逐一 HTTP 200 且字节哈希与发布包一致；新文含5个FAQ，机场与节点受保护页面未进入发布包。F190审稿器拒绝了其 writer 生成的未落盘替代稿，不能称实际发布文件通过 F190；已按原始问题单、页面内容及在线文件独立核对。Search Console授权报表不可直接取得，25号新文收录与展示未知，计划12月2日、9日复看。

## 2026-11-24

- 上线 [Clash Verge Rev Fedora 45 界面显示不全排查](https://jiedianshouce.com/articles/clash-verge-rev-fedora-gui-incomplete/)：依据官方 #8716 单个开放报告区分窗口显示、配置验证与内核启动日志，不推断通用根因或已修复版本。深修 [Linux 改端口报 `missingcommand gsettings`](https://jiedianshouce.com/articles/clash-verge-rev-linux-change-port-missingcommand-gsettings/) 旧文，补清理与回滚路径，注明 PR #8717 尚未合并。
- [24号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-24/)上线30份、13地区。825个跨历史去重候选中101份通过单次真实代理请求预筛，97份完成首轮双出口完整测试，72份通过请求与下载，62份通过两家地区来源核验。发布前原选30份中23份复测合格；089、033、008、062、088、019、085退出，078、007、025、030、071、006、096换入。最终每份两端各至少9/10次HTTPS请求成功，262144字节固定下载均成功；地区证据与请求复测时间在日期页分开记录。短测不保证此刻或长期可用，未做海豚测速及目标客户端实机导入。
- 24日复查23号历史包19/30、4号历史包21/29通过双端请求与固定下载；历史地区未重核，原总包仍含未过配置。机场16个公开入口13个200、3个403，榜单15家卡片、枫叶位置及商业展示未由本次发布改动。Search Console 直连无法取得授权报表，最近可用完整7日仍为11月13至19日318展示、6点击；24号新页索引与展示未知。
- 合并线上已有英文指南和其他文章入口后部署53个文件；53份文件均返回200且哈希与合并包一致，30份节点单文件、总包、固定订阅及证据通过线上核对，sitemap为220条且无重复。机场页整页哈希与凌晨记录不同，但不在发布包内；标题、H1、canonical、15张卡片和枫叶位置核对一致。F190对未落盘的替代稿给出REJECT，不能称其通过；实际发布文件按来源、节点证据、元数据和在线验收复核。

## 2026-11-23

- 上线[Clash Verge Rev Linux 端口保存报 `missingcommand gsettings` 排查](https://jiedianshouce.com/articles/clash-verge-rev-linux-change-port-missingcommand-gsettings/)：依据官方 #8707 单个 Ubuntu 26.04 报告，区分保存端口、回滚和系统代理状态；未把个案写成通用根因。深修[Hiddify Linux TUN `exit status 127` 旧文](https://jiedianshouce.com/articles/hiddify-linux-tun-exit-status-127/)，按版本、安装来源、授权和第一条错误分流；官方 #2411 已关闭，但后续 5.5.5 `.deb` 个案不支持声称全部版本已修复。
- [23号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-23/)上线30份、15地区。23日重新抓取696个跨历史去重候选，71份通过真实代理预筛、63份完成首轮双端测试、44份请求下载通过、37份双来源地区核验通过。原选30份发布前复测只有24份合格；024、028、037、049、050、053退出，003、027、049（不同配置）、070、072、073换入。最终30份于北京时间03:02:59至03:11:34经本机与VPS各10次HTTPS代理请求和固定262144字节下载，均达到每端至少9次且下载成功；本轮出口IP哈希与11月22或23日两家地区来源记录一致。乌克兰退出、墨西哥加入，地区总数仍15；短测不保证随后可用，未做海豚测速或目标客户端实机导入。
- 23日复查22号原30份中20份、4号原29份中19份通过双端请求与下载；4号另有7份实测未过、3份VPS测试未完成，22号另有10份实测未过。历史地区未重核，旧总包未改。机场16个公开入口13个200、3个403，榜单15家卡片、枫叶位置、价格评级和85折展示未改。
- 线上57个发布文件均200且与包哈希一致，30份单文件、总包、固定订阅及证据可访问；上线后更新记录追加验收结果并再次验明200及哈希。27组线上320/390/1366像素检查无问题，197条sitemap URL无重复，关键页无断链。Search Console直连跳登录页；最近可用完整7日仍为11月13至19日318展示、6点击，23号新页索引与展示未知。F190审查员拒绝了writer另行生成的未落盘替换稿；其有效事实问题已修入实际发布文件，不能宣称F190通过。

## 2026-11-22

- 上线 [Clash Verge Rev 订阅 UnknownIssuer 证书错误排查](https://jiedianshouce.com/articles/clash-verge-rev-subscription-invalid-peer-certificate-unknownissuer/)；依据官方 #8198 单个 macOS 用户报告与导入文档，区分证书验证、URL 输入、HTTP 响应和更新后无节点。未将个案推广为通用缺陷。深修[订阅更新失败总排查](https://jiedianshouce.com/articles/subscription-update-errors/)，补证书错误分流，并收窄缺原始来源的版本及系统服务断言。
- [22号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-22/)上线30份，覆盖16个出口地区：773个跨历史去重候选，105份真实代理预筛通过，首轮76份双出口请求与下载通过，55份双来源地区核验通过；最终55份复测中43份完整达标。入选配置上线前再次经两台不同公网出口各10次HTTPS请求与固定下载复测，30份通过；其中一份替换项为单独复测。请求与下载、地区核验、上线前复测分别标注时间，短测不保证长期可用。
- 22日历史复查：4号原29份中22份、21号原30份中16份通过双出口请求与下载；地区未重核，历史总包仍包含失败项。失败状态已标在对应日期页和下载旁。机场16个公开入口为13个200、3个403；榜单15家卡片、枫叶位置、价格、评级和85折入口均未改，商业字段仍待逐项原文核验。
- Search Console最近完整7日为11月13日至19日：318展示、6点击、CTR 1.9%、平均排名10.2；索引报告截至11月16日为168已编入、444未编入，含下载等非文章URL。22号新页的索引与展示未知，11月29日和12月6日复看。线上54个变更文件均200且哈希一致，30份单文件、总包、证据、RSS、sitemap及48组响应式检查通过。F190完成独立审查，但其自行生成的替代稿因与提交HTML哈希不符而被拒绝；该替代稿未发布，实际发布文件由Codex逐项复核。

## 2026-11-21

- 上线[Clash Verge Rev 订阅链接无效专项](https://jiedianshouce.com/articles/clash-verge-rev-invalid-subscription-url-http-https/)：按官方问题单 #8683、#8684 与导入文档区分即时 URL 提示、远程订阅入口、本地 YAML、联网错误和解析阶段。问题单没有通用根因或修复版本，本站未实机复现客户端逐字提示；[原导入指南](https://jiedianshouce.com/articles/free-nodes-import-clash-verge-rev/)压缩重复意图并修正无依据的版本、文件同步、404 与延迟判断。
- [21号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-21/)上线30份、覆盖11个出口地区。765个跨历史去重候选中93份通过真实代理请求预筛，第一轮63份通过双出口请求与下载、55份通过两家地区来源核验；最终复测55份，50份达完整标准，从中选30份不同端点和 `server` 字段发布。完整标准为两台不同公网出口各10次真实HTTPS代理请求、各至少9次返回204、固定262144字节下载均成功且双来源地区一致。短测不保证长期可用，未做海豚测速或目标客户端实机导入。
- 21日复查20号原30份，22份通过双出口请求与下载、8份未过；4号原29份，21份通过、8份未过。两批未重核地区，历史总包均经成员核对确实含未过配置，日期页逐条标注。机场16个公开入口13个200、3个403；榜单15家卡片、枫叶位置、价格、评级及85折入口未改，商业字段仍缺逐项原文。
- 首页、节点入口、归档、文章库、故障专题、站内搜索、RSS、sitemap 和每日记录同步。F190最终审查为PASS；53个线上文件均200且哈希与发布包一致，30份单文件和总包可下载，48组线上移动端/桌面检查通过，机场总页字节哈希与发布前相同。Search Console 最近完整7日（11月12日至18日）292展示、5点击，索引报告截至11月16日为168已编入、444未编入；21号新页的索引与展示未知，计划11月28日和12月5日复查。

## 2026-11-20

- 上线[Clash Verge Rev TUN `reject loopback connection` 精确排查](https://jiedianshouce.com/articles/clash-verge-rev-tun-reject-loopback-all-nodes-error/)，依据官方仓库单一用户报告与 Mihomo 文档区分服务、接口和回环日志；深修既有 TUN 总页及虚拟接口诊断页，系统代理页移除无法证明的旧核验日期。新文没有本站实机复现或维护者确认的通用根因；精确日志与一般 TUN 断网各归唯一主页面。
- [20号免费节点日期记录](https://jiedianshouce.com/free-nodes/2026-11-20/)发布30份配置，覆盖12个出口地区、3种协议；30个端点和 `server` 字段互不重复。上线前两台不同公网出口各做10次真实 HTTPS 代理请求和固定262144字节下载，最终名单两端均至少9/10成功且下载成功，出口 IP 与当天两家地区来源核验记录一致。最后复测中004、074、080、082退出，027、032、034、044换入；不沿用退出配置的较早成功结果。短测不保证持续可用，海豚测速与目标客户端实机导入未完成。
- 19号原22份于20日复查13份请求及下载通过、9份未过；4号原29份22份通过、7份未过，地区均未重核。16号历史下载旁补17日13/20通过提示，17号归档入口补齐，14号更新记录在搜索和 RSS 中统一为20份。首页、固定入口、文章库、专题、搜索、RSS与sitemap同步；58个发布文件线上200且哈希一致，30个单文件与总包可下载，48组手机/桌面线上检查通过。机场15家卡片与枫叶位置保持，机场总页字节哈希未变。
- Search Console 20日返回401，最近可用完整日仍为15日，20号新页索引、展示和点击未知；第7日与第14日按查询和唯一主页面复查。机场既有价格、评级和优惠缺逐字段原始证据，F190对包含该旧页面的整批审查仍给出拒绝；本次未修改受保护机场展示，不把线上可访问当成商业事实已核实。
- 公开页面文案纠错：11月8日已发布内容在更新归档和节点归档里的错误“预览”标签改为“已发布”；清理其他已发布页面、节点历史帖和文章库遗留的发布前措辞。5号每日记录的“准备稿”摘要改为更新记录；14号RSS和搜索摘要的旧11条改为已发布的20条。另修正4个旧页的“准备稿”措辞，其中10月28日节点页原称没有下载入口，但当前总包HTTP 200，现说明下载可访问不代表节点仍可用。共24个线上文件按当前版本哈希校验后替换并验收；枫叶页仅将“当前预览”改为“当前页面”，商业字段与节点下载未改。新增公开文案检查脚本，扫描线上322个HTML、JSON及XML文件，发布准备标签为0；内部发布前审查不进入公开页面。

## 2026-11-19

- 全站逻辑巡检后热修复14个线上HTML：首页最新节点入口改指向已发布的19号批次；首页、文章库和故障专题移除18/19号内容的错误“预览”“未发布”状态；更新记录及10至19号九篇每日记录修正旧摘要、错误日期标签和结构化数据中的页面指向；下载页结构化数据改回自身。没有发布20号准备稿，也没有改机场榜单或节点下载。14个文件线上HTTP 200且逐一与修复包SHA-256一致；sitemap中163页复查均200，8个关键页面在320/390/1366宽度完成24组浏览器检查。服务器回滚备份为`/opt/jiedianshouce-free-node/private/logic-hotfix-20261119-sk_m1_36`。此项是公开页面状态和元数据纠错，不代表Search Console索引或商业事实已核实。
- 新增[Hiddify macOS `duplicate column name: profile_override` 排查](https://jiedianshouce.com/articles/hiddify-macos-duplicate-column-profile-override/)，依据Hiddify官方Issue #2078与SQLite官方文档，把本地数据库迁移错误与普通订阅失败分开；先保留数据并只读核对，不宣称通用修复。深修[Clash Verge Rev TUN旧文](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)，加入macOS服务IPC启动分支，并将官方 #8488 单一个案与Windows #8474分开。
- [19号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-19/)上线22份单节点YAML、总包和固定订阅 `latest.yaml`，覆盖12个国家或地区、5种协议、5个公开来源。14个公开来源跨历史端点去重后803条候选，74条预筛通过，68条在两个独立公网出口各做10次真实HTTPS代理请求与262144字节固定下载；发布前25份两端请求与下载通过，24份取得出口IP，最终22份两家地区来源一致。原30份预览保留16份、退出14份、换入6份；测试窗口北京时间01:47:21至01:57:05，地区复核完成于01:58:16。短测不保证此刻或长期可用，未做海豚测速或目标客户端实机导入。
- 18号原30份复测22份完整通过、8份未过；4号原29份22份请求与下载通过、7份未过，17号原30份26份请求与下载通过、4份未过，后两批地区未重核，原历史包仍含未过配置。11号历史总包入口补15份关闭代理证书校验的风险说明，10月部分缺原始记录的旧测试断言收窄。机场公开入口16个中13个200、3个403；机场页面未进入本批发布包，商业断言缺证据仍待逐项核实。
- 上线前合并了当前生产的固定订阅、首页及新增页面改动，修复`/download/`一处404内链，sitemap移除canonical指向21号的10月22日非规范页。58个发布文件在线HTTP 200且哈希与发布包一致；185条sitemap记录、RSS、搜索、22份下载及48组线上移动/桌面检查通过。Search Console只读API于11月19日01:07返回401；最近完整日仍是11月15日24展示、0点击，11月9日至15日228展示、13点击，索引报告截至11月13日150已编入、396未编入。19号新页索引与展示未知；11月26日及12月3日复看。F190此前因机场既有商业断言证据冲突拒绝整批预览，该缺口没有因本次发布而消失。

## 2026-11-18

- 新增[Clash Verge Rev Windows 更新 Mihomo 报 `os error 32` 排查](https://jiedianshouce.com/articles/clash-verge-rev-windows-mihomo-upgrade-os-error-32/)：依据官方 #8672 用户个案、v2.5.10 源码和 Microsoft 文件共享模式说明分辨内核文件发布、服务安装与 TUN 故障。#8672 未被当作普遍故障。深修[免费节点不能用了](https://jiedianshouce.com/articles/free-node-not-working/)，补来源获取、格式解析、真实代理请求、固定下载与地区核验的分流；保留旧页主意图与受保护元数据。
- [18号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-18/)上线30份单节点 YAML 与总包，覆盖13个国家或地区、5种协议。14个公开来源地址中13个返回200，跨历史端点去重后有1211条新候选；124条完成双出口各10次真实HTTPS请求及固定下载，97条通过请求与下载，60条核对两家地区来源，58条初次完整合格。初版30条上线前复测仅19条仍过，移出015、017、133、019、045、032、020、022、073、036、039；换入003、007、009、025、026、029、033、057、132、135、141并重测双出口请求、下载与地区。最终30份测试窗口北京时间12:50:52至12:58:32。短测不保证此刻或长期可用，未做海豚测速或目标客户端实机导入。
- 18日复查[17号原30份](https://jiedianshouce.com/free-nodes/2026-11-17/)为26份通过请求与下载、4份未过；[4号原29份](https://jiedianshouce.com/free-nodes/2026-11-04/)为22份通过、7份未过。两批地区未重核，原下载未改且仍含本轮失败配置。机场16个公开入口13个200、3个403，机场榜单15张卡片、枫叶专属位置、价格流量评级和85折入口未改。
- F190独立审查`PASS`且必修项0；58个发布文件线上HTTP 200并与包内哈希一致，48组线上移动及桌面检查无问题。GSC最近完整日11月15日24展示、0点击；11月9至15日228展示、13点击、CTR 5.7%、平均排名10.3；索引报告更新至11月13日为150已编入、396未编入，其中已抓取未编入示例多数为下载/RSS。新文与日期页收录和展示未知，11月25日及12月2日按目标查询和唯一主页面复查。

## 2026-11-17

- 新增[v2rayN Ubuntu 22.04 `e_sqlite3` 与 `GLIBC_ABI_DT_RELR` 排查](https://jiedianshouce.com/articles/v2rayn-ubuntu-2204-e-sqlite3-glibc-abi-dt-relr/)：依据官方问题 #10565、#9895 与安装包说明，区分应用初始化、Core 启动和代理请求阶段；保留官方 Ubuntu 22.04+ 安装说明与维护者针对个案建议 Ubuntu 24+ 的差异。深修[通用 Core 启动失败旧文](https://jiedianshouce.com/articles/v2rayn-core-start-failed/)，补阶段分流、证据要求与来源边界，旧文主意图不变。三篇英文文章的失效内链改为现有中文文章并标明语言。
- [17号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-17/)上线30份单节点 YAML 与总包，覆盖11个国家和地区、5种协议。14个公开来源地址采集，跨3095个历史端点去重后有1930条新候选；169条完成双公网出口各10次真实 HTTPS 请求及固定下载，60条做双来源地区核验。上线前剔除请求未达门槛的671、700、706、760及地区冲突的708，换入复测通过的669、018、005、022、013。最终30份在北京时间11:33:22至11:38:25完成双端请求、下载与地区核验；短时结果不保证当前或长期可用，未做目标客户端实机导入或海豚测速。
- 17日复查[16号原20条](https://jiedianshouce.com/free-nodes/2026-11-16/)为13条通过双端请求与下载、7条未过；[4号原29条](https://jiedianshouce.com/free-nodes/2026-11-04/)为22条通过、7条未过。两批地区未重核，旧总包仍含未过配置，页面已分别标注。本轮请求失败率不称丢包率。
- 机场16个公开入口13个 HTTP 200、3个403；缺少可核对的新结算及退款条款，15张卡片、枫叶位置、商业字段、85折入口和机场页面字节均未改。F190 最终独立审查 PASS、0项必改；62个发布文件线上 HTTP 200 且哈希一致，48组移动/桌面检查无问题。Search Console 最新完整日11月14日为30展示、2点击；11月8至14日为229展示、15点击、CTR 6.6%、平均排名10.5；11月13日索引报告为150已编入、396未编入，其中多数未编入示例是下载文件。新页索引与展示未知，11月24日和12月1日复查。

## 2026-11-16

- 新增[Clash Verge Rev `fake-ip-filter invalid domain` 排查](https://jiedianshouce.com/articles/clash-verge-rev-fake-ip-filter-invalid-domain/)：依据官方问题 #8462、Mihomo 问题 #3116 与官方通配符语法说明，限定为配置加载阶段的精确报错；含判断表、可回退步骤、限制、5个FAQ和自然内链。深修[系统代理开启后无法上网](https://jiedianshouce.com/articles/clash-verge-rev-system-proxy-no-internet/)，补配置校验后到实际流量接管的分层诊断及来源边界。
- [16号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-16/)上线20份原配置及总包，覆盖14个国家和地区、6种协议。公开来源快照采于14至15日；16日对94份去重原配置做双端测试，56份通过请求、下载和双来源地区核验，其中27份未设置跳过代理证书校验。入选20份在08:27:23至08:28:57再次完成双端各10次真实HTTPS请求、固定下载与双来源地区核验，20份通过。短时结果不保证当前或长期可用；海豚与目标客户端实机导入未做。
- [4号原29条](https://jiedianshouce.com/free-nodes/2026-11-04/)于16日08:19至08:22复查，21条通过请求与下载，编号01、02、05、06、08、21、24、29未过；地区本轮未重核，旧总包仍含失败配置。机场16个公开入口13个200、3个403；榜单、枫叶位置、商业字段与85折入口未改。
- 首页、文章库、专题、搜索、RSS、sitemap与每日记录同步。49个发布文件线上200且哈希与冻结包一致，39组线上移动/桌面检查通过，机场两页与发布前字节相同。Search Console 最近可核对完整7日仍截至11月4日（268展示、7点击）；10月23日索引报告为67已编入、29未编入，不据此声称16号新页已收录。11月23日至30日按目标查询与页面复查。

## 2026-11-14

- 新增[Hiddify Windows VPN/TUN `HiddifyCli.exe` 提权报错排查](https://jiedianshouce.com/articles/hiddify-windows-tun-hiddifycli-elevation-required/)：限定官方 Issue 个案的事实边界，提供判断表、可回退步骤、限制、5个FAQ及自然内链。深修[Clash Verge Rev TUN断网页](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)，补同设备、同网络和同节点的路由前后对照；旧文URL、标题、H1和canonical不变。
- [14号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-14/)上线20条、12个国家和地区：补充轮24个公开来源尝试，20个取回；9593条跨历史去重候选中先筛1500条，260条进入完整双出口测试，193条通过请求与下载门槛。与原11条合并的47份实际配置初复测留36条。上线前两轮掉线配置均剔除；最后26份不改名的实际文件同轮复测25份合格，选其中20份发布。北京时间04:43:00至04:44:46，两台不同公网出口各完成10次真实HTTPS请求及262144字节下载，两家IP地区来源一致。短时结果不保证当前或长期可用；其他客户端实机导入和海豚测速未做。
- 14号复查[4号原29条](https://jiedianshouce.com/free-nodes/2026-11-04/)和[13号原20条](https://jiedianshouce.com/free-nodes/2026-11-13/)：分别20条、19条通过双端请求与下载，旧总包含失败配置，地区本轮未重核。机场16个公开入口13个200、3个403；机场榜单和枫叶展示未改。
- 首页、固定入口、归档、文章库、搜索、RSS及sitemap同步。F190冻结预览审查PASS、0项必改；46个发布文件线上200且哈希一致，20份单节点和总包均可下载，39组手机/桌面检查及站内搜索通过。GSC最近可核对完整7日仍截至11月4日的268展示、7点击；14号新页索引与排名未知，11月21日至28日按查询和页面复查。

## 2026-11-13

- 新增[sing-box auto_redirect nftables 明确报错专项](https://jiedianshouce.com/articles/sing-box-auto-redirect-nftables-operation-not-supported/)：依据官方TUN文档与Issue #4588，区分Linux系统规则安装失败、权限、默认接口和远程规则集问题，含判断表、步骤、限制、5个FAQ及自然内链。深修[Clash Verge Rev系统代理断网页](https://jiedianshouce.com/articles/clash-verge-rev-system-proxy-no-internet/)，补同网址显式本地端口对照；旧页URL、标题、H1与canonical不变。
- [13号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-13/)发布20条、10个国家和地区：11个公开来源、568条跨历史去重候选、30条双端测试，23条通过初次地区核验；23份实际YAML复测后剔除3条，最终20条通过两台不同公网出口各10次HTTPS请求、固定262144字节下载及两家地区来源核验。短时结果不保证当前或长期可用，海豚测速未执行。
- 13号复查[4号原29条](https://jiedianshouce.com/free-nodes/2026-11-04/)和[12号原15条](https://jiedianshouce.com/free-nodes/2026-11-12/)：分别21条、11条通过双端请求和固定下载，8条、4条未过；地区本轮未重核。历史页与下载旁标明最新状态，原总包仍含失败配置。
- 首页、固定免费节点页、文章库、故障专题、每日记录、搜索、RSS及sitemap同步。机场16个公开入口13个200、3个403；机场榜单及枫叶展示未改。F190冻结预览审查PASS、0项必改；41个文件线上HTTPS 200且哈希一致，39组手机/桌面检查与站内搜索通过。GSC最近可核对完整7日仍截至11月4日的268展示、7点击；13号新页索引与排名未知，11月20日至27日复查。

## 2026-11-12

- 新增[v2rayNG allowInsecure has been removed 配置加载故障专项](https://jiedianshouce.com/articles/v2rayng-allowinsecure-removed-tls-config/)：依据官方 Issue #6141及发布说明，区分旧字段拒绝、证书握手与网络超时，含判断表、步骤、限制、5个FAQ及自然内链。深修[已连接但无法上网旧文](https://jiedianshouce.com/articles/v2rayng-connected-no-internet/)，补配置尚未加载时的分流，保留其标题、H1与canonical。
- [12号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-12/)发布15条、6个国家和地区：11个公开来源中9个贡献新候选，659条跨历史端点去重，29条完成两台不同公网出口各10次HTTPS请求与固定262144字节下载；18条初次通过门槛及地区核验，实际文件复测剔除3条，最终15条进入下载。短时结果不保证当前或长期可用，海豚测速未执行。
- 12号复查[4号29条](https://jiedianshouce.com/free-nodes/2026-11-04/)：22条通过两端请求与固定下载，7条未过，地区未重核；下载旁标明最新状态，旧总包仍含未过配置。11号原29条Clash YAML不变，新增sing-box JSON 29条与VLESS/SS链接10条；格式检查不等于目标客户端实机导入或连接成功。
- 首页、文章库、故障专题、更新记录、搜索、RSS及sitemap同步。机场公开入口13个200、3个403，枫叶频道与85折入口200；机场榜单与枫叶展示未改。F190冻结预览审查PASS、0项必改；发布38个文件及随后3处文案修正均经线上哈希验收，39组移动/桌面检查通过。GSC最近可核对完整7日仍截至11月4日的268展示、7点击；12号新页索引与排名未知，11月19日至26日复查。

## 2026-11-11

- 新增 [Hiddify tunnel-per-resolver 字段解析报错专项](https://jiedianshouce.com/articles/hiddify-tunnel-per-resolver-unknown-field/)：依据官方 Issues #2295、#2203 区分配置获取、字段解析和连接阶段，提供判断表、步骤、限制、5个FAQ及自然内链。深修[Hiddify订阅更新后无节点](https://jiedianshouce.com/articles/hiddify-subscription-updated-no-nodes/)，补明确解析错误的分流；原标题、H1与canonical不变。
- [11号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-11/)上线29条、12个国家和地区：900条跨历史端点去重候选，59条完成两台不同公网出口各10次真实HTTPS请求和固定262144字节下载，30条通过两端请求/下载门槛，其中1条地区资料冲突剔除；29份实际下载YAML再次双端复测并经两家地理来源核对。15条配置启用跳过代理服务器证书校验，已逐条标注；优先展示代理TLS且未跳过校验的03、23，总包选择组把03列首位。短时通过不保证持续可用，海豚测速未执行。
- 11号复查[10号35条](https://jiedianshouce.com/free-nodes/2026-11-10/)、[9号26条](https://jiedianshouce.com/free-nodes/2026-11-09/)和[4号29条](https://jiedianshouce.com/free-nodes/2026-11-04/)：分别29、21、21条通过两端请求与下载，6、5、8条未过；旧批次地区未重核。逐条下载旁显示本次状态，旧总包保留原始配置。
- 首页改为指向11号批次并移除过期10月信息；补齐订阅故障总入口统计代码，同步文章库、专题、更新记录、搜索、RSS和sitemap。机场16个公开入口13个200、3个403，缺新结算证据，机场评级与枫叶展示未改。53个发布文件线上HTTPS 200且哈希一致，36组手机/桌面检查通过，独立冻结审查PASS、0项必改。GSC完整7日仍仅可核对截至11月4日的268展示、7点击；新页索引与排名未知，11月18日至25日复查。

## 2026-11-10

- 新增 [v2rayN gzip 订阅导入失败专项](https://jiedianshouce.com/articles/v2rayn-subscription-gzip-import-failed/)：依据官方仓库 Issue #10138 与 HTTP 编码文档，区分请求失败、压缩响应处理和导入后列表为空，含判断表、操作步骤、限制及 5 个 FAQ。深修[通用订阅导入指南](https://jiedianshouce.com/articles/clash-v2rayn-subscription-import/)，增加“已取回却导入失败”的分流和自然内链；旧文 URL、标题、H1、canonical 不变。
- [10号免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-10/)上线 35 条、14 个国家和地区：524 条跨历史端点去重候选，44 条完成两台不同公网出口各 10 次真实 HTTPS 请求和固定文件下载；35 条满足两端门槛及两家地理来源一致。中文地区名的实际 35 份配置再次双端复测通过。短时结果不保证持续可用，请求失败率不是丢包率，海豚测速未执行。
- 10号复查[9号26条](https://jiedianshouce.com/free-nodes/2026-11-09/)和[4号29条](https://jiedianshouce.com/free-nodes/2026-11-04/)历史配置：前者25条请求/下载通过、第26条两端0/10且下载失败；后者22条请求/下载通过、7条未通过。地区本次未重核，不能称通过项今日完整合格；旧总包保留为历史配置并标出失败项。
- 机场16个公开入口13个返回200、3个403，缺少新的结算与退款证据，机场评级、枫叶位置和既有说明未改。55个发布文件线上HTTP 200且哈希一致，36组移动/桌面检查通过；F190冻结版独立审查PASS、0项必改。较新Search Console报告仍缺，10号新页索引、展示和排名未知；11月17日至24日按查询和页面复查。

## 2026-11-09

- 新增 [Clash Verge Rev 服务内核首次 IPC 超时后重试成功的判断](https://jiedianshouce.com/articles/clash-verge-rev-service-core-ipc-timeout-retry/)：依据官方仓库 Issue #8480、#8474 区分已恢复的首次告警、持续启动失败和控制接口卡住；提供判断表、实际请求核验、限制及 5 个 FAQ。深修 [TUN 断网旧文](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)，增加控制接口故障分流，收窄缺证的跨平台恢复断言，保留原 URL、标题、H1 和 canonical。
- [11月8日节点历史帖](https://jiedianshouce.com/free-nodes/2026-11-08/)及固定入口增加9日复查标记：27条中24条未过双端请求或下载，3条通过请求和下载但出口地区未核验。旧下载仅作历史配置，不宣称今日可用。9号前四轮2773条候选中6条完成双端测试，初选1条在实际文件复测时失败；随后第五轮新增163条候选、50条完成双端测试，27条初选后实际文件复测淘汰本地仅7/10的一条，最终[9号节点页](https://jiedianshouce.com/free-nodes/2026-11-09/)发布26条、12个国家和地区。
- 9号节点批次总计2936条跨历史去重候选、56条完成双端各10次HTTPS请求及固定文件下载；26份单节点YAML、汇总YAML和3份脱敏证据与线上文件哈希一致。F190对冻结节点预览独立复审PASS、0项必改；发布38个文件均HTTP 200且哈希一致，固定入口、历史归档、每日记录、站内搜索、RSS、sitemap及21组手机/桌面检查通过。请求失败率不是丢包率，海豚测速未执行，短时结果不保证当前可用。
- F190对本次三个内容冻结页面的独立审查PASS、0项必改；先行内容包9个文件线上HTTP 200且哈希一致。机场评级和枫叶详情未改。较新Search Console报表仍未取得，新文及9号节点页的收录、展示与排名未知；计划在11月16日至23日按查询和页面复盘。

## 2026-11-08

- 按用户要求恢复[枫叶机场评测页](https://jiedianshouce.com/airports/maple-relay/)原有标题和H1，并同步站内搜索摘要与该URL的sitemap更新日期；正文仍说明历史套餐与85折须在结算页核对，不把旧宣传当作当期实测。`/airports/`的“机场评级”标题、H1、canonical和主要意图未改。已有搜索词列入保护地图；恢复标题不等于Google排名立即恢复，待7–14天核对Search Console。
- 新增[v2rayN macOS TUN跨核心切换端口占用专项](https://jiedianshouce.com/articles/v2rayn-macos-tun-core-switch-port-in-use/)：依据官方问题记录区分监听端口、进程和核心切换阶段，含判断表、恢复顺序、限制、5个FAQ及自然内链。深修[Clash Verge Rev系统代理断网旧文](https://jiedianshouce.com/articles/clash-verge-rev-system-proxy-no-internet/)，增加macOS写入失败个案与分阶段排查；近可用7日该旧页21展示、0点击，具体查询与排名尚未取得。
- [10月24日历史节点帖](https://jiedianshouce.com/free-nodes/2026-10-24/)核对6份单文件与总包顺序，撤回无法逐条映射旧截图的性能结论。8号复查4号批次29条：18条通过、5条失败、6条未核验；7号批次12条：6条通过、5条失败、1条未核验，状态置于历史下载旁。
- 发布[11月8日免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-08/)：8份公开来源、1338条跨历史去重候选、66条完成两台独立出口各10次HTTPS请求与固定下载；28条初选，实际文件复测剔除原编号20，最终15个国家和地区、27条下载（VLESS 25、VMess 2）。结果仅代表北京时间8号02:41至02:52的短时窗口；用户明确要求上线前不再重测，故没有声称发布时仍可用。海豚测速未执行。
- 机场16个公开入口核对为13个HTTP 200、3个403；无可核对的新商业条款，不改价格、评分、排序和枫叶历史数值。F190对冻结预览独立审查PASS、0项必改。发布54个文件线上均返回200且哈希一致；27份单条下载、总包和5份当批脱敏证据可访问。RSS、sitemap、站内搜索、36组手机与桌面检查通过；`/free-nodes/`的H1与canonical保持稳定，`/airports/`文件与发布前完全同哈希。
- 最近可用Search Console完整7日仍为10月29日至11月4日：268展示、7点击、CTR 2.6%、平均排名9.6。索引报告最后更新10月23日，67已收录不是当前数；较新报告无法访问，不推断本批已收录或带来流量。约11月14日核对查询、页面与索引变化。

## 2026-11-07

### 夜间机场选购与新手入口聚焦修订

- 北京时间11月7日23:58上线：机场主页面补5类需求判断表和16个公开入口的逐项状态证据，并明确旧评级与展示顺序仅为历史资料；选购指南补倍率成本算例、购买前步骤及可点击的判断表和内链；新手入口补付费服务与短时免费节点的分流，并修正规则模式下的连接判断。核心机场及免费节点的URL、标题主体、H1和canonical保持稳定。
- 本次未新增节点或替换下载，7号发布的12条仍只代表当批短时测试。5个发布文件线上HTTP 200且哈希一致，站内搜索、HTTPS、robots、sitemap、结构化数据、抽样下载与15组手机/桌面检查通过；F190最终独立审查PASS。网站每日更新记录补记本次动作。
- Search Console于11月7日读取：10月29日至11月4日268展示、7点击、CTR 2.6%、平均排名9.6；网页索引报告最后更新10月23日，67已收录不作为实时数量。11月14日前后复查机场主页面及选购指南的查询与页面表现，不保证收录或流量增长。

### 内容与节点

- 新增 [Clash Verge Rev 远程配置 `invalid yaml` 排查](https://jiedianshouce.com/articles/clash-verge-rev-remote-profile-invalid-yaml/)：依据官方固定提交、配置文档和公开问题记录，区分 HTTP 获取、YAML 解析、缺字段及更新后无节点，提供判断表、操作步骤、限制、6 个 FAQ 与自然内链。深修 [订阅更新失败总排查](https://jiedianshouce.com/articles/subscription-update-errors/)，补阶段判断表和安全核对步骤，保留原主意图。
- [10月23日历史节点帖](https://jiedianshouce.com/free-nodes/2026-10-23/)核对11个单文件与总包的对应关系，不追认旧测速或当前可用性。[11月4日批次](https://jiedianshouce.com/free-nodes/2026-11-04/)于7号复查29条：17条短时通过、6条请求或下载失败、6条出口或地理证据未完成，页面明确区分原测试与本次复查。
- 发布 [11月7日免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-07/)：9份公开来源、四轮480条新候选、38条完成独立双端测试，初选13条。实际下载配置发布前复测时原第7条在两端均0/10且固定下载失败，剔除后最终8个国家和地区、12条VLESS节点上线。页面分开记录初测、地理核验及最终复测北京时间；短时结果不保证长期可用，未执行海豚测速。

### 验收与资料边界

- 发布包37个文件均在线返回HTTP 200且哈希一致；12个单条下载、总包及6份脱敏证据可访问。13个重点页面结构、36组移动端及桌面检查、站内搜索、RSS、sitemap 133 URL通过；`/free-nodes/`和`/airports/`保留主入口意图、H1及canonical。修订12条预览经F190 `gpt-6-astra`独立复审为PASS、0项问题。
- 机场16个公开入口中13个HTTP 200、3个HTTP 403，枫叶公开Telegram频道可访问；无新的可核对套餐和退款字段，榜单与枫叶约¥5/月、45GB/月、约¥0.111/GB保持稳定。7号Search Console最新查询、页面和索引报告仍未取得，不据此声称新增收录、展示或排名；取得最近完整日及近7日数据后再按唯一主页面复盘。

## 2026-11-06

### 当日日更与免费节点

- 新增 [Hiddify Linux VPN/TUN `exit status 127` 排查](https://jiedianshouce.com/articles/hiddify-linux-tun-exit-status-127/)：按授权进程与共享库加载阶段诊断，引用官方问题记录，限定个案边界；安装与订阅为空由原有页面继续承接。深修 [Clash订阅更新后无节点](https://jiedianshouce.com/articles/clash-subscription-updated-no-nodes/)，补 `proxy-providers` 二次获取、权限、代理组引用和覆写的判断顺序。
- 核对 [10月19日历史节点帖](https://jiedianshouce.com/free-nodes/2026-10-19/) 的5个单文件与总包顺序，只证明文件对应，不追认旧测速或今天可用。
- 发布 [11月6日免费节点记录](https://jiedianshouce.com/free-nodes/2026-11-06/)：9份公开来源文件、四轮抽样580条配置，57条完成双端测试；44条达标后再次在站点VPS和独立本地出口各完成10次HTTPS请求与固定文件下载，两端均44/44通过。最终13个国家和地区的44条全部上线，页面、选择弹窗和配置名使用中文地区名并附代码。统计为请求失败率，未执行海豚测速。
- 生产发布67个文件，线上67个文件哈希一致；44个单文件、总包44条、证据映射及固定页弹窗44行一致，站点地图130个URL。12个重点页面结构审计、27次手机/桌面布局检查和站内搜索均通过。最终冻结发布包经F190 `gpt-6-astra`直接审查为`PASS`、0项问题。机场16个公开入口仍为13个HTTP 200、3个HTTP 403，无新商业字段证据；Search Console最新报表未取得，不推断新增收录或排名。

### 机场资料与故障排查

- [机场资料参考榜](https://jiedianshouce.com/airports/)保留综合比较入口与枫叶固定位置，将普通区12项明确标为历史参考顺序；全球云、飞猫云、光速云移入不参与排序的待核验区。旧价格、评分与风险不再作为现行购买依据。
- [全球云](https://jiedianshouce.com/airports/globalcloud/)、[飞猫云](https://jiedianshouce.com/airports/flycat/)和[光速云](https://jiedianshouce.com/airports/guangsuyun/)详情页撤下缺少原始条件的性能数字，并交代旧套餐及评分的核验边界。飞猫云当前官方购买入口缺少可公开复核证据，暂不提供购买跳转；不推断服务关闭。
- [节点罗盘](https://jiedianshouce.com/airport-selector/)改按历史价格与流量严格过滤，最多显示四家普通候选，枫叶单独固定展示；普通候选只按页面明示的历史成本、流量或价格排序，不用旧评分和线路标签推断实际适配性。搜索索引已补上节点罗盘入口。
- 深修[Clash Verge Rev 开启TUN后无法上网](https://jiedianshouce.com/articles/clash-verge-rev-tun-not-working/)：增加直连、系统代理、TUN三状态同条件对照，修正绝对化判断，FAQ增至五条并同步结构化数据；系统代理失败与服务安装失败继续由既有专页承接。

### 验收与数据边界

- 六个页面及节点罗盘脚本、搜索数据、sitemap共九个发布文件与线上哈希一致；另补一条站内搜索索引后复验为零问题。六页在320、390、1366像素下共18项检查通过，站内搜索和节点罗盘无结果状态可正常使用；免费节点页面及11月5日总包仍可访问。
- F190最终冻结稿由`gpt-6-astra`完成独立审查并返回PASS、0项问题。尚无最新Search Console查询及索引导出，不能据此宣称新增收录、展示或点击。

## 2026-11-05

### 文章与搜索意图

- 新增 [v2rayN geosite.dat 缺失或 EOF 排查](https://jiedianshouce.com/articles/v2rayn-geosite-dat-missing/)，聚焦 Xray 启动日志明确指向 Geo 文件的情形，与普通 Core 启动失败页面分工；依据公开源码、文档和问题记录给出判断、恢复步骤、限制及 FAQ。
- 深修 [Clash Verge Rev 开启系统代理后无法联网](https://jiedianshouce.com/articles/clash-verge-rev-system-proxy-no-internet/)，补具体个案证据边界与诊断记录；[10月20日免费节点历史帖](https://jiedianshouce.com/free-nodes/2026-10-20/)核对8个单文件和总包并修正历史标签，不追认旧测速或当前可用性。

### 免费节点与站点维护

- 发布 [11月5日免费节点测试记录](https://jiedianshouce.com/free-nodes/2026-11-05/)：9份公开来源、360条跨历史去重候选、37条完成独立双端测试。原拟17条经发布前两端复测后剔除4条，最终9国13条（VMess 5条、VLESS 8条）进入下载；仅代表测试时的短时结果，无海豚第三方结果。
- 同步固定免费节点页、首页、文章库、专题、搜索、RSS、sitemap和每日更新记录。34个发布文件线上哈希一致；13个单条下载、总包13条、逐条证据映射和固定页13行均通过验收。7个页面在320、390、1366像素下检查无溢出、缺图或多H1，站内搜索能找到新文章与日期页。
- 机场16个公开入口核对为13个HTTP 200、3个HTTP 403；枫叶公开Telegram频道可访问。未获得新套餐证据，机场价格、评分和排序保持稳定。Search Console最新查询、页面及索引报告仍不可访问，不能据此次发布推断收录或排名；下次可取得报告时按页面及查询对照复盘。

## 2026-11-04

### 文章与搜索意图

- 新增 [sing-box 远程规则集冷启动失败排查](https://jiedianshouce.com/articles/sing-box-remote-rule-set-startup-failed/)，依据官方规则集与版本文档，区分远程文件获取、缓存、格式解析和客户端订阅更新；含判断表、恢复步骤、限制、FAQ与内链。
- 深修 [移动与高级客户端比较](https://jiedianshouce.com/articles/mobile-advanced-proxy-clients/)，增加订阅URL、远程规则集、本地规则文件的分流与新故障页反向链接。
- 核对 [10月18日免费节点历史帖](https://jiedianshouce.com/free-nodes/2026-10-18/) 的16份单条文件与合并文件对应关系；旧截图测试时间和逐条归属仍未知，不追认旧测速结论。

### 免费节点与站点维护

- 发布 [11月4日免费节点测试记录](https://jiedianshouce.com/free-nodes/2026-11-04/)：14份公开来源文件、409条跨历史去重候选、67条完成独立双端测试、43条初测达连通及地区门槛、37条保留TLS证书校验；最终29条不同出口通过两端下载配置复测并上线，分布于12国，协议为VLESS 8条、VMess 2条、启用TLS的HTTP代理19条。
- 上线前29条在站点VPS与本地独立公网出口再次各做10次HTTPS请求及一次262144字节固定文件下载，两端29条均通过，单条文件哈希与受测配置一致。测试仅代表当时短时状态；本期无海豚结果，请求失败率不写成丢包率。
- 同步首页、固定免费节点页及国家选择弹窗、历史归档、文章库、问题排查、每日更新记录、站内搜索、RSS和sitemap。发布包48个文件线上均返回200且哈希一致；移动端与桌面验收通过。
- 机场16个公开入口核对为13个HTTP 200、3个HTTP 403，跳转无变化；枫叶公开频道HTTP 200。无新套餐证据，不改其约¥5/月、45GB/月与约¥0.111/GB及榜单位置。Search Console完整查询、页面和索引报告仍不可读，不推断新增收录或排名。

## 2026-11-03

### 统计覆盖修复

- 发现 121 个站点地图页面中有 8 页漏装现有 GoatCounter 前端统计，包括 11 月 2 日、3 日免费节点页及 3 日新文章。已逐页补齐，线上复查 121/121 页均恰好加载一次统计脚本；原有访问量只能视作已覆盖页面的记录，不代表全站真实访客总数。
- 此次只修复统计脚本覆盖，不改正文、节点配置或下载。页面浏览与下载请求应分开统计；不同 IP 数不能直接称为真人数。

### 文章与收录维护

- 新增 [Hiddify WARP `netip.ParsePrefix("/24")` 精确错误排查](https://jiedianshouce.com/articles/hiddify-warp-parseprefix-empty-ip/)，结合官方指南与公开问题记录给出判断表、恢复步骤、限制、FAQ和自然内链；不把个案当成通用修复。
- 实质深修 [Hiddify 完整教程](https://jiedianshouce.com/tools/hiddify/)，区分 WARP 地址前缀错误与普通订阅无节点；相关旧文增加差异化入口，不拆同义薄页。
- 同步首页、工具与问题排查专题、文章库、固定免费节点页、历史归档、站内搜索、RSS 和 sitemap。四个重点页面的标题、H1 与 canonical 对照原版保持稳定。没有完整 Search Console 查询与索引报告，不声称新增收录或排名。

### 免费节点与证据

- 发布 [11月3日双端测试帖](https://jiedianshouce.com/free-nodes/2026-11-03/)：13 个公开来源文件，390 条跨历史新候选，28 条完成网站 VPS 与本地独立公网出口测试，10 条满足完整门槛并进入下载；出口分布在 10 个国家，协议为 VLESS 7 条、Trojan 2 条、VMess 1 条。
- 两端原始测试各执行 10 次 HTTPS 请求与一次 262144 字节固定文件下载，入选者均至少 9/10 成功，两个 IP 地理来源核对出口国家。10 份单条文件与合并文件均和受测连接参数指纹一致。上线前简短复测两端 10 条均通过；其中一条服务器端两次请求曾有一次短时握手失败，补做 10 次为 10/10。请求失败率不是丢包率，本期没有海豚结果。
- 深修 [10月16日历史帖](https://jiedianshouce.com/free-nodes/2026-10-16/)：8 份单条配置与合并文件逐一匹配，明确现存归档缺少可归属的旧测速和地区证据，不倒填历史。

### 机场与线上验收

- 公开入口复核 16 项：13 个 HTTP 200、3 个 HTTP 403，无可核对状态或跳转变化；没有新套餐证据，枫叶既有约 ¥5/月、45 GB/月及约 ¥0.111/GB 保持不变。
- 生产站 31 个发布文件全部返回 HTTP 200，公开内容与发布包哈希一致；3 个新页面、10 条下载、脱敏证据、robots、RSS、sitemap、搜索数据及 320px/1366px 布局通过验收。仓库不保存节点配置、服务器地址、探针出口或未脱敏日志。

## 2026-11-02

### 文章与站内入口

- 新增 [Clash Verge Rev `set system dns failed: exit code 1` 排查](https://jiedianshouce.com/articles/clash-verge-rev-set-system-dns-failed-exit-code-1/)，区分系统代理、TUN、DNS 与基础网络，依据官方 Issue 收窄 Tailscale/WireGuard 冲突的事实边界。
- 实质深修 [代理 DNS 解析失败排查](https://jiedianshouce.com/articles/proxy-dns-failure/)，补充错误层级判断、并行 VPN 单变量对照、受管设备停止条件和精确错误反向内链。
- 同步首页、问题排查、文章库、免费节点主页、历史归档、每日更新记录、站内搜索、RSS 与站点地图；没有新增同义薄页或改变 `/free-nodes/`、`/airports/` 的核心搜索意图。
- 深修月付与长期套餐、节点地区选择、晚高峰测速、机场优惠与风险四篇既有专题，加入可核对公开数据、判断表、复测方法、限制和FAQ；没有新建近义页面。

### 免费节点与证据

- 发布 [11月2日双探针测试记录](https://jiedianshouce.com/free-nodes/2026-11-02/)：150 条跨历史新候选，40 条完成站点 VPS 与本地 Windows 两个独立公网出口测试，11 条完整合格；本期下载收录 10 条，另 1 条只作合格备选。
- 每端对每条执行 10 次真实 HTTPS 请求和一次 262144 字节固定文件下载；入选条目两端均至少 9/10 成功、固定文件成功、出口观察一致，并由两家 IP 地理来源给出一致国家结果。
- 测试配置、单条 YAML 与聚合 YAML 建立独立哈希和去显示名称后的连接参数指纹，10 条均通过等价检查。仓库不保存可直接连接的配置、服务器地址、探针出口或未脱敏日志。
- 修复固定页下方仍残留11月1日3条按钮、下载和证据的问题；加强候选、完成测试、合格与进入下载的状态说明，并为10月14日历史帖补充缺失证据边界。

### 机场资料与验收

- 公开入口核对 16 项：13 项 HTTP 200、3 项 HTTP 403、0 项其他失败。没有新的可核对套餐变化，枫叶约 ¥5/月、45GB/月及约 ¥0.111/GB 保持不变；Telegram 频道可公开访问。
- 线上验收检查 27 个关键 URL，覆盖文章、深修页面、下载、脱敏证据、HTTPS、canonical、结构化数据、robots、站点地图、RSS、站内搜索和受保护页面，问题数为 0。
- 建立[错误库](docs/ERROR-REGISTRY.md)和回归门禁；质量修复后复核118个sitemap页面与341个不同站内链接，问题数为0。
- 更正误标为11月3日的日期页、更新记录、下载与证据目录、站内入口、RSS、搜索数据和sitemap；原始测试时间及节点配置哈希保持不变。

## 2026-11-01

### 文章与站内入口

- 新增 [v2rayN 运行 Core 失败排查](https://jiedianshouce.com/articles/v2rayn-core-start-failed/)，区分内核文件、权限、端口与配置阶段，提供判断表、恢复步骤、限制及 FAQ。
- 实质深修 [v2rayN 使用指南](https://jiedianshouce.com/tools/v2rayn/)；补强月付与按量、优惠与风险、地区节点、晚高峰测试、AI 与流媒体五篇专题的来源、核验时间和事实边界。
- 清理旧页面的内部草稿话语，并同步首页、文章库、问题排查、每日更新记录、站内搜索、RSS 与站点地图的自然入口。

### 免费节点与证据

- 发布 [11月1日独立测试记录](https://jiedianshouce.com/free-nodes/2026-11-01/)：31 个公开来源文件入口、3,300 个去历史端点候选，18 条完成两端复核；最终提供 3 条配置，出口国家为法国、波兰、日本。
- 上线前复测发现初稿第 03 条两端固定下载失败，已剔除；原第 04 条经两台不同公网出口主机和两家 IP 地理来源一致核验为日本，列作最终第 03 条。每条合格配置在两端各完成 10/10 次真实 HTTPS 请求及固定文件下载。
- 未取得海豚第三方测速结果，不报告海豚丢包率；短时请求结果不代表长期稳定、隐私安全或流媒体解锁。仓库不保存可直接连接的配置、服务器地址或未脱敏日志。

### 机场资料与验收

- 公开入口核对 16 个：13 个 HTTP 200、3 个 HTTP 403。没有新的可核对套餐变化，排名、价格和退款结论保持稳定；403 仅表示访问受限，不能推断服务停运。
- 线上检查通过：26 个部署文件与审核包哈希一致；新文章、深修文章、日期页、下载、证据、HTTPS、canonical、结构化数据、站点地图、RSS、站内搜索及 390 像素移动端布局均可用。

## 2026-10-31

### 新增与深修

- 新增[FlClash config.yaml 为空与切换配置失败排查](https://jiedianshouce.com/articles/flclash-config-yaml-empty-profile-switch/)，按本地文件、当前配置指针、远程获取和版本差异组织判断表、操作步骤、限制与FAQ。
- 实质深修[FlClash 使用与排错指南](https://jiedianshouce.com/tools/flclash/)，补充四阶段定位、安全恢复顺序和官方资料证据边界；没有机械改日期或拆分同义薄页。
- 新页面已同步问题排查、工具、文章库、更新归档、RSS、站点地图与站内搜索，并从既有正文加入自然内链。
- 强化工具目录与专题导航中的v2rayN、FlClash精确报错入口，并在节点罗盘、地区选择和机场推荐指南中增加ChatGPT机场及家宽/住宅IP的证据核验分流。
- 本轮没有新增同义页面、修改标题主体或机械更新日期；四个重点页面的站内入口分别由4、4、4、5个增加到6、6、6、8个。

### 事实边界与发布保护

- 机场公开入口仅做只读核验；没有足够新证据时，不改写套餐、流量、倍率、付款、退款或风险结论。
- 本次免费节点证据链没有达到发布门槛，因此 `/free-nodes/`、历史帖和下载文件保持不变；不复用旧测试结果冒充当天数据。
- 线上验收复核新增页与深修页的单一H1、canonical、结构化数据、内部链接和移动端表格容器，并对免费节点与机场目录做发布前后哈希保护。

## 2026-10-30

### 新增与深修

- 新增[v2rayN ArgumentOutOfRange_Count 与节点列表为空排查](https://jiedianshouce.com/articles/v2rayn-argumentoutofrange-count-subscription-empty/)，按获取、解析、导入和恢复阶段组织判断、限制与FAQ。
- 实质深修[Clash Verge Rev 与 v2rayN 订阅导入](https://jiedianshouce.com/articles/clash-v2rayn-subscription-import/)，补充恢复点、四阶段判断和安全恢复顺序。

### 免费节点

- 发布[2026-10-30 免费节点实测历史帖](https://jiedianshouce.com/free-nodes/2026-10-30/)；跨历史去重后取得2,483条新候选，76条通过真实代理预筛并完成固定后端第三方测速。
- 最终14条达到连通、0%丢包、双IP国家一致且出口互不重复的严格门槛；失败、高丢包、地区冲突和单源缺失结果均未进入下载。
- 六个完成批次保留原始海豚证据、完成时间和SHA-256；GitHub不保存可直接连接的节点配置或服务器地址。

### 一致性修复与防复发

- 修复追加节点后网站首页、免费节点固定页、下载弹窗、每日更新记录、RSS、更新归档和站内搜索仍显示旧批次数量的问题。
- 复核免费节点日期页、14个单条下载、总下载、证据图、站点地图、canonical、结构化数据与关键状态码。
- 增加[每日发布一致性清单](docs/DAILY-PUBLISH-CHECKLIST.md)：当前批次只允许出现一次；日期、候选数、测试数、合格数、链接和下载文件在全部公开入口必须一致，否则发布验收失败。

## 2026-10-29

### 新增与深修

- 新增[Clash Verge Rev 无法选择配置、Socket 错误排查](https://jiedianshouce.com/articles/clash-verge-rev-cannot-select-profile-socket-error/)，按配置解析、内核启动、端口占用、权限和系统服务阶段给出判断方法。
- 实质修订订阅更新失败指南，补充 HTTP 状态、空内容、格式不兼容、客户端缓存和安全边界，不以机械改日期代替更新。
- 修正 2026-10-19 免费节点历史记录中的证据与表述边界，保留原日期 URL。
- 工具入口新增 Clash Verge Rev、Shadowrocket、v2rayN、v2rayNG 与 Hiddify 的具体故障导航，强化已有正文的自然内链。

### 免费节点

- 发布[2026-10-29 免费节点实测历史帖](https://jiedianshouce.com/free-nodes/2026-10-29/)；本批次收集 946 条历史排除后的新候选，171 条通过真实代理请求预筛，发布时已有 79 条完成第三方海豚测速。
- 严格门槛仍为连通、丢包率 0–10%且两个 IP 地理来源一致，最终发布 3 条严格合格记录。
- 另有 1 条丢包率 20% 的结果被单独标为“观察”，不计入严格合格数量；页面与下载说明均明确区分两种状态。
- GitHub 仅记录公开方法、数量和证据边界，不存放节点配置、服务器地址、私人订阅或未脱敏日志。

### 收录质量与线上验收

- 统一首页、免费节点入口、更新归档和 2026-10-29 历史帖的日期、批次与下载入口，清除面向用户的旧批次混用。
- 修复更新归档的 canonical、Open Graph 与 Twitter 元数据，并同步首页、工具页、更新记录和站点地图。
- 复核新增与改动页面的单一 H1、self-canonical、JSON-LD、内部链接和移动端样式；核心页面、下载、测速证据、robots.txt 与 sitemap.xml 均返回 HTTP 200。
- `/free-nodes/`与`/airports/`的 URL、标题主体、H1、canonical 和主要搜索意图保持稳定。
- 内容审计发现部分机场详情页仍缺少足够公开套餐与风险证据；这些页面将按可核对来源逐篇补充，不使用批量填充或无来源断言。

## 2026-10-28

### 全站质量优化

- 为全站105张表格增加统一移动端横向滚动容器；390px浏览器实测中，抽查页面均无整页横向溢出且可滚动至表格末列。
- 深修Surge、sing-box、Stash、FlClash与Karing五篇既有客户端教程，增加官方资料核对、排错判断表、恢复顺序与事实边界；保留原URL、标题主体、H1和canonical。
- 为订阅转换安全、订阅泄露处理、免费节点测速指南、Clash Verge系统代理排错与枫叶机场资料页各增加4条相关内链。
- 保留海豚测速原PNG证据，另生成29张960px WebP展示缩略图；生产验收确认无重复`loading`属性，抽查缩略图均完成解码且原图链接仍存在。
- 删除或收窄无法逐条证实的旧比较和平台断言，并明确区分官方功能、本站编辑建议与未完成实测。

### 新增与修订

- 新增[机场订阅转换安全专题](https://jiedianshouce.com/articles/subscription-conversion-safety/)，区分服务方原生格式、本地、自托管和公共在线转换的信任边界。
- 深度修订[订阅链接泄露处理](https://jiedianshouce.com/articles/protect-subscription/)，补充转换输入、输出、客户端及备份留存的完整清理链路。
- 发布[2026-10-28免费节点实测历史帖](https://jiedianshouce.com/free-nodes/2026-10-28/)及14条不同出口下载；GitHub不存放节点配置、服务器地址或私人订阅。
- 两批候选分别检查8个和2个公开来源，排除各自历史端点后完成真实代理请求预筛与第三方海豚测速。
- 最终记录美国10条，英国、俄罗斯、芬兰、澳大利亚各1条；Shadowsocks 4条、Trojan 10条。

### 线上验收

- 站点地图104个网址全部返回HTTP 200；新增页面已同步首页、文章库、站内搜索、RSS和站点地图。
- 14个单条下载、总下载和两张海豚原图均已验证；总配置SHA-256为`9c0cdc12007c596047ab6cb72803677c985a4c264eb362ab834dfb6919ca8a40`。
- `/free-nodes/`与`/airports/`的URL、标题主体、H1和canonical保持不变。
- 发布历史帖使用2026-10-28批次日期，正文单独标明实际测试发生于2026-10-27，不将历史结果写成持续可用承诺。

## 2026-10-27

### 新增与重做

- 新增 ChatGPT 机场核验专题，区分官方支持地区、出口 IP、网页会话和错误阶段。
- 新增 Claude 机场核验专题，分别处理网页、Claude Code 与 API。
- 新增 Gemini 地区与账号资格专题，区分出口、账号类型、年龄和具体功能。
- 新增 Codex 连接排查专题，覆盖登录、仓库授权、环境准备、任务联网和 Git 推送。
- 新增 Netflix 节点级核验专题，区分代理提示、片库观察与实际播放，不制作无证据的机场排名。
- 家宽、住宅 IP 与机房 IP 的识别边界和核验方法。
- 支付方式、退款限制、到账路径与付款风险专题。
- 按量付费、低倍率、月付和总成本比较专题。
- 香港、日本、新加坡、美国等地区节点选择方法。
- Clash、Clash Verge、v2rayN、Shadowrocket、Surge、sing-box 与 v2rayNG 客户端选择及导入边界。
- ChatGPT、Claude、Gemini、Codex 与流媒体可用性的逐平台核验方法。
- 机场优惠码、折扣、免费试用和长期付款风险历史专题。
- CN2、BGP、中转、直连、晚高峰与低延迟线路测试专题。

### 实质修订

- IP 检测页增加出口 IP、ASN、地区一致性、住宅/机房标签与 DNS 泄漏解释，保留原检测工具和隐私边界。
- 机场推荐指南补齐证据层级、公开字段和风险说明。
- 文章库、站内搜索和站点地图加入本次页面入口。
- 首页精选内容同步到 2026-10-27，并增加家宽与 IP、套餐付款、代理客户端、AI 与流媒体等专题入口。
- 新增 [专题导航页](https://jiedianshouce.com/topics/)，将已有实质文章按问题聚合，不批量生成同义薄页面。
- RSS 同步每日更新、免费节点历史帖与专题导航；关于页增加 GitHub 双向入口。
- 修复机场榜单专题正文被公共横向布局压成竖排文字的问题；正文恢复纵向阅读，表格在小屏幕可横向滚动。
- 全站 99 个 HTML 页面切换到新版本样式文件，避免浏览器继续使用旧缓存。

### 免费节点

- 发布 [2026-10-27 免费节点实测历史帖](https://jiedianshouce.com/free-nodes/2026-10-27/)。
- 排除 4503 个历史及已测端点；补充来源获得 23 条新候选，22 条通过真实代理请求预筛。
- 使用第三方海豚测速的华南—深圳电信 IPv6 2Gb 后端，按平均速度降序执行连通性测试。
- 仅保留连通、丢包率 0–10%，且两个 IP 地理来源国家级结果一致的节点。
- 去除重复出口后，最终公开 14 条不同出口记录；GitHub 不提供节点配置或服务器地址。

### 线上验收

- 本次页面、站点地图、robots.txt 与下载入口返回 HTTP 200。
- 新页面已加入站点地图、文章库和站内搜索。
- 核心页面标题、H1 与 canonical 保持稳定。
- 全站静态检查确认 99 个页面均有移动端视口、单一 H1 与 canonical；站点地图 96 个网址全部返回 HTTP 200。
- 内容补齐后全站共104个HTML页面；站点地图101个网址全部返回HTTP 200，新专题已同步文章库、专题导航、站内搜索和每日更新记录。
- 实质重写 AI 与流媒体核验总入口：改为逐平台导航、证据层级、固定测试步骤和 FAQ；删除无法充分核对的旧断言与过期页面状态，保留原 URL、标题、H1 和 canonical。
- 总入口及 ChatGPT、Claude、Gemini、Codex、Netflix 五篇专题均返回 HTTP 200；总入口的五条专题内链已逐条验证。
- 公开搜索结果是否收录仍取决于搜索引擎后续抓取，不把提交站点地图写成已收录。
