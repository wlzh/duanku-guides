# 大陆访问 Cloudflare 自建站太慢？免费两步配 Cloudflare 优选加速，实测均值 3.672s → 0.534s

二是 EdgeOne、ESA 承载大陆，腾讯云 EdgeOne、阿里云 ESA 走 Provision 接入，AxisNow 在你的账号里同步配置，费用按它们各自的套餐走，和 Cloudflare、AxisNow 的账单互不相干，EdgeOne 国际版有免费档，大陆加速需要中国站备案。

> 完整图文与持续更新版本：[大陆访问 Cloudflare 自建站太慢？免费两步配 Cloudflare 优选加速，实测均值 3.672s → 0.534s](https://869hr.uk/2026/tech/cloudflare-china-accel/)

## 内容信息

- 原文：https://869hr.uk/2026/tech/cloudflare-china-accel/
- 更新：2026-12-05
- 分类：技术
- 专题：技术
- 关键词：Cloudflare、CDN加速、大陆访问、网站加速、优选域名
- 视频：https://www.youtube.com/watch?v=lQVbAw-z42E
- 系列：[出海网络搭建](../series/overseas-network.md)

## 正文

<!-- 文章摘要 -->
> 
托管在 Cloudflare 上的站点，海外访客秒开、大陆访客转圈，这是免费套餐的结构性问题。本期拿一个真实站点完整演示解决办法：用 AxisNow 聚合边缘给域名接上智能调度，从接入、路由规则到前后测速，每一步都有真实操作截图。...

## 视频教程

<div class="video-container">[在 YouTube 观看视频](https://www.youtube.com/watch?v=lQVbAw-z42E)</div>

## 视频介绍

本视频由 短裤AI分享 制作，时长约 29 分钟。

## 大陆访问 Cloudflare 自建站太慢？免费两步配 Cloudflare 优选加速，实测均值 3.672s → 0.534s

## 本期重点

托管在 Cloudflare 上的站点，海外访客秒开，大陆访客转圈，这是免费套餐的结构性问题。本期拿一个真实站点完整演示解决办法，用 AxisNow 聚合边缘给域名接上智能调度，从接入、路由规则到前后测速，每一步都有截图。实测全网平均耗时从 3.672 秒降到 0.534 秒，失败探测点从 36 个降到 2 个。适合被大陆访问速度困扰的个人站长，照着做就能配完。

本期主题概览：默认绕行海外与调度直连的对比

## 认识CF

Cloudflare 是全球规模最大的那一档 CDN 和安全服务商。把域名的 DNS 托管给它，记录点亮那朵小黄云（Proxied），站点就接进它遍布全球的边缘网络。静态内容就近缓存，DDoS 流量在边缘洗掉，HTTPS 证书自动签发，缓存规则、WAF、Workers 这些面板也都配齐。免费套餐不限流量，这是大量个人站长把站点挂在它上面的根本原因。

## 挂靠状态

这次当试验品的是我的评论站，最典型的挂靠状态。一条 A 记录指向源站，小黄云点亮，剩下的全交给 Cloudflare。

挂靠 Cloudflare 后的典型状态：一条 A 记录，小黄云点亮

## 全球加速

挂靠之后，它给的加速是「全球通用」式的。访客从离他最近的节点拿内容，源站只处理回源请求。对欧美、东南亚大部分地区，这个体验确实好。

## 大陆短板

问题出在大陆。Cloudflare 有官方的「中国网络」方案，和京东云合作，节点落在境内，但只对企业契约客户开放，跟个人站长没什么关系。免费、Pro 套餐的用户，大陆访客的请求会被解析到海外节点，多数时候落在美西，运气好点是香港、新加坡。跨境链路晚高峰一拥，延迟和丢包一起上门，体感就是转圈。

## 改造前测速

空口无凭，先测一把。ITDOG（itdog.cn）是大陆多地区、多运营商的免费 HTTP 测速站，全国各省的探测点同时请求站点，给出均值、最快最慢和地图。这是改造前的成绩。

改造前 ITDOG 全网测速：均值 3.672 秒，36 个探测点失败

## 解析统计

全部节点平均 3.672 秒，中国联通平均 5.443 秒，36 个探测点直接超时失败，地图上满屏的黄和红。再看解析统计，各探测点拿到的应答全部来自 Cloudflare 的 Anycast 节点。也就是说，大陆访客全被发去了海外。

改造前的解析统计：应答 IP 位置清一色 Cloudflare Anycast

## 社区优选

社区这些年的土办法叫「优选」。原理一句话，从大陆看，Cloudflare 的任播地址段里总有几段线路比默认解析到的更好，那就把域名 CNAME 到一个社区维护的优选域名上，让它返回那些更好的地址。

## 优选局限

它能快一点，但底子是静态的。不分运营商，不做探测，优选域名自己挂了，你的站点跟着遭殃，这等于把选路外包给了一个没有承诺的好心人。

默认解析与调度后的路径差别

## 调度思路

我的判断是，选路这件事本来就该由一个调度层来干，按地区、按运营商、按实时探测结果分流，谁出事就绕开谁。以前这是企业级 GTM 的玩法，现在 AxisNow 把它做成了免费注册就能用的控制台。下面正式开配。

## 两步流程

先把性质说清楚。你不是在搬家，是给域名多接一条可选的路，Cloudflare 上的缓存、证书、安全规则全程不动，访客无感知。整个流程分两步，先一键解锁，再上调度。

两步接入的完整流程

## 准备清单

动手前要有四样东西。一个已在 Cloudflare 上代理、开着小黄云的子域名，比如 www.example.com，裸域名和通配符不支持，这是 DNS 协议对 CNAME 的限制，业务放 www、裸域做 301 跳转就好。域名的 DNS 完整托管在 Cloudflare，免费套餐即可。一张 Cloudflare API Token。一个 AxisNow 账号，dashboard.axisnow.io 免费注册。

## 建立令牌

登录 Cloudflare，进 API 令牌页面创建 Token。权限不用自己琢磨，AxisNow 向导第一步会列出所需清单，照着逐项勾，资源范围圈到域名所在的 zone 就够了。

按清单建 Token：权限逐项勾选

## 保存令牌

Token 的值只在创建当时显示一次，建好直接贴进 AxisNow，别落地存进明文文件。

Token 摘要：值只显示一次

## 连接账号

登录 AxisNow 控制台，左侧导航点「快速入门」。第一步填域名、连 Cloudflare，输入业务域名，把刚才的 API Token 粘进去。这一步只读取信息，不改动 Cloudflare 的任何配置。

向导第一步：填域名、贴 Token

## 检测报告

第二步看检测报告。向导把 zone 的事实一条条摆上页面，公网当前解析、所在 zone、套餐、DNS 托管方式、记录类型、代理状态、SSL 加密模式、Custom Hostnames 配额都在上面。红色「拦截」项说明硬前提不满足，比如记录是 DNS only、域名已指向 Shopify/Vercel 这类平台，按提示处理完点「再检查一次」。黄色「警示」项能继续但有代价，先看明白再往下走。

检测报告：逐项体检，过不过都给你标明白

## 自动准备

第三步点「开始」，自动准备。AxisNow 会在你的 zone 里依次准备四样东西，分别是回源记录（cfsaas- 开头的 Proxied 记录）、与域名同名的自定义主机名（Custom Hostname）、对应证书、一次站点自检。页面每几秒自动刷新，通常几分钟完成，准备期间访客走原来的路。完成时页面直接画出当前解析链，业务域名 → 服务 CNAME → cfsaas- 回源记录 → Cloudflare。

准备完成：解析链一目了然

## 一键切换

第四步点「切换」，全程唯一真正发生的改动在这里。域名的 DNS 记录从「小黄云 Proxied」变成一条 DNS only 的 CNAME，指向 AxisNow 生成给你的服务 CNAME。切完页面逐项点亮，公网解析已更新、流量落到服务 CNAME、访客仍到达 Cloudflare、站点 HTTPS 正常响应。

切换完成：四项全绿

## 验证切换

切完可以在自己电脑上验证，一条命令就够。
```bash
dig +short www.example.com
```
ANSWER 第一行是那条 CNAME（指向服务 CNAME），第二行是它调度到的入口，此刻仍是 Cloudflare。也就是说切换后流量还是全部走 Cloudflare，站点行为和之前完全一样，这一步得到的不是加速，是一个可调度的入口。想反悔，控制台随时点「恢复记录」，原始记录原样写回，立刻回到老路径。

## 两种接法

解锁只是搭好调度体系，服务里现在只有 Cloudflare 一家边缘，第二步是往服务里再加一家大陆方向更快的边缘。边缘提供商有两种接法，添加弹窗里写得很清楚。Provision 是配置同步，授权 AxisNow 进你的账号，替你在 Cloudflare、CloudFront、腾讯云 EdgeOne、阿里云 ESA 里创建并同步配置。Steer 是仅调度，只登记一个接入地址让它参与调度，配置自己管，自建节点、任何现成的边缘都走这条路。

添加边缘提供商：Provision 与 Steer 两种方式

## 登记优选

这次演示选的是最省事的组合，用 Steer 方式登记一个社区维护的大陆优选域名 saas.sin.fan，零成本，一分钟搞定。

以 Steer 方式登记社区优选域名：CNAME 一填就行

## 两家边缘

加完之后，服务里就是两家边缘。cfsaas- 入口是 Cloudflare 那家，配置已同步；saas.sin.fan 仅参与调度。

服务里已有两家边缘

## 优选风险

这里得把话说诚实。社区优选域名是好心人维护的公共入口，没有 SLA，稳定性和安全性都取决于维护者；而且它的入口地址不是 Cloudflare 官方分配的，和 Cloudflare 服务条款的边界关系，我认为属于灰色地带。拿来当演示、当过渡完全够用，要长期给正式业务承载大陆流量，更稳妥的是下一步的两条路子。

## 正经路子

长期给正式业务承载大陆流量，更稳妥的是下面两条路子，成本都不高。一是自建大陆优化节点，在面向大陆优化的线路上开 Linux 实例，比如阿里云香港的大陆优化 EIP，每个地区至少两台，用官方一键脚本部署成边缘节点，再以 Steer 方式加进来，费用就是几台 VPS。二是 EdgeOne、ESA 承载大陆，腾讯云 EdgeOne、阿里云 ESA 走 Provision 接入，AxisNow 在你的账号里同步配置，费用按它们各自的套餐走，和 Cloudflare、AxisNow 的账单互不相干，EdgeOne 国际版有免费档，大陆加速需要中国站备案。

Provision 与 Steer 的分工

## 路由规则

第三步，一条路由规则，把大陆流量交给快路。两家边缘都在服务里了，但默认所有流量还是走 Cloudflare，要用规则告诉调度层，中国大陆的访客在两家之间按实时质量挑快的。「流量调度」标签页添加规则，地域选「中国」，模式选「质量优选」，这个模式会综合延迟、波动和近期稳定性给每家边缘打分，自动选综合最优的一家，拨测 URL 已经自动填了业务域名。

新建路由规则：地域中国，模式质量优选

## 勾选目标

拨测点勾上中国大陆，是控制台推荐的一批多线节点，下面的两家边缘都勾进调度目标。

勾拨测点，两家边缘都进调度目标

## 规则完成

创建完成。现在服务里两条规则，默认范围固定走 Cloudflare，海外访客不受影响；中国范围在两家之间质量优选。

规则创建完成：默认 + 中国两条

## 拨测机制

规则跑起来之后，背后是拨测在干活。托管拨测点每 30 秒向规则内每家边缘发一轮 HTTPS 请求，一轮内过半拨测点异常才算这轮异常，连续多轮异常才切换，恢复后同样要连续多轮正常才切回，防止来回抖动。官方口径是故障切换两到三分钟完成。

拨测与故障切换机制

## 实时评分

几分钟后回到评分面板，两家的中国区成绩出来了。sin.fan 45.4 分、首字节 P95 3.80s；cfsaas 入口 44.7 分、4.09s；可用性都是 100%。按质量优选，大陆流量从这一刻起落在快的那家上。

评分面板：两家的中国区实时成绩

## 改造后测速

源站没动，Cloudflare 那边也没动，加的一家边缘、一条规则而已。这是改造后的成绩。

改造后 ITDOG 全网测速：均值 0.534 秒，地图整片绿

## 应答明细

全部节点平均 0.534 秒，改造前是 3.672 秒；中国电信 0.621 秒、中国联通 0.280 秒、中国移动 0.383 秒，联通改造前是 5.443 秒；失败从 36 个降到 2 个，剩的两个移动探测点是 10 秒超时上限。更有说服力的是明细，各探测点实际拿到的应答 IP，位置从 Cloudflare Anycast 换成了大陆运营商机房，电信的落在深圳、上海，联通的落在上海、天津，移动的落在天津。调度是真的把大陆流量留在了境内。

改造后明细：应答 IP 落在大陆运营商机房

## 前后对比

数字分开讲完了，并排看更直观。左图改造前满屏黄红，右图改造后整片绿，底部是均值、联通均值、失败数三组关键数字。

改造前后对比：均值 3.672s → 0.534s，失败 36 → 2

## 对照数据

开发者在飞书教程里也贴了自测数据，演示站默认解析均值 1.072 秒，配完调度后 0.503 秒，方向和我跑出来的一致，都是配完调度后降到半秒上下。你的站点基础线路不同，收益会有出入，所以切前切后各跑一次 ITDOG，看自己的数字最实在。整趟流程下来，我实际花的成本是零。

## 免费原理

看到这你可能想问，Cloudflare 官方的 CNAME 接入要 Business 套餐，为什么 AxisNow 免费就能接。Cloudflare 的免费套餐只支持完整托管接入，DNS 在它家，小黄云记录直接解析到它的地址，这条路上没有可以被第三方 CNAME 指向的入口。直觉方案是把记录改成 DNS only 再 CNAME 出去，但完整托管模式下 DNS only 意味着 Cloudflare 不再代理这个域名，WAF、缓存、Workers 全部失效，等于把 Cloudflare 从架构里删掉了，而不是让它成为其中一家。官方给的正路是 Partial（CNAME）接入，只对 Business 及以上套餐开放，还要求把 DNS 整体迁出 Cloudflare。

## 另一扇门

Cloudflare for SaaS 就是那另一扇门。这个产品本来是给 SaaS 平台用的，平台在自己的 zone 里为客户域名创建自定义主机名（Custom Hostname），客户域名 CNAME 过来，Cloudflare 按平台 zone 的配置为它服务。关键是这个能力免费套餐就能用，而它恰好提供了完整托管缺失的东西，一个可以被 CNAME 指向的入口。

## 核心巧劲

自定义主机名的流量按它所属 zone 的配置处理，选哪个 zone 当 SaaS zone，决定生效的是哪套配置。AxisNow 不另建 zone，直接把域名所在的 zone 本身当 SaaS zone，在里面为你的域名创建同名 Custom Hostname。收益是三连的。配置不用搬，WAF、缓存规则、Workers 仍是这张 zone 的配置，对新入口照常生效；源站不用改，回源时的 Host 和 SNI 仍是你的域名；DNS 和套餐不用变，Token 只需要这一张 zone 的权限。这也是全程只要一张 Token、几分钟搞定、随时一键恢复的原因，它没有搬动你的任何东西，只是在你的 zone 里多开了一个入口。

解析链和回源原理

## 回源原理

准备阶段你会看到 zone 里多出一条 cfsaas- 开头、带随机后缀的 Proxied 记录，内容和你原来的源站记录一样，控制台的 SSL/TLS › Custom Hostnames 里也会多出你的域名，证书状态 Active。这条记录是整条链路自己的回源域名。没有它，Cloudflare 回源时会把你的域名再解析一遍，解出来的还是 Cloudflare 自己，自己回源到自己，就报 Error 1000。有了它，回源目标变成这条记录，TLS 握手的 SNI 也随之换成 cfsaas- 域名，HTTP 层的 Host 依然是你的域名。最值得记住的就是这个变化，回源 SNI 换了，Host 没换，源站侧要不要跟着改，看你源站怎么配的。

## 源站适配

源站要不要跟着改，按类型对号入座。自建源站（Nginx/Caddy/宝塔/1Panel），给 cfsaas- 域名补一张证书，或直接上泛域名证书一次覆盖，省事做法是用 Cloudflare Origin CA 免费签一张 *.example.com，SSL 模式保持 Full (strict) 不动。托管平台（Vercel/Render/Fly.io/Koyeb/Netlify 等），把 cfsaas- 域名在平台里加为自定义域名即可。对象存储类源站改不了证书的话，把 SSL 模式从 Full (strict) 降为 Full。Cloudflare Tunnel、HTTP 协议源站什么都不用做。Cloudflare Pages 的自定义域名不支持这套解锁。

## 配置全景

解锁只是入口，聚合边缘的完整面板值得过一遍。服务（Service）是业务管理单元，边缘提供商一家家挂在下面，Provision 与 Steer 可以在同一个服务里混用。策略一次配置、同步多家，缓存控制、访问控制、限速、响应头，以及一键清除多家 CDN 的缓存，你在边缘控制台自建的规则同步时原样保留。证书按服务走，一张可以覆盖服务内多个域名，Let's Encrypt 加一次 CNAME 就能自动签自动续，也可以上传自己的。路由规则就是前面演示的 Geo & ISP 调度，地域能细到运营商，按需组合。

大陆与海外双线路调度全景

## 调度挂了

这个我专门去文档里确认过。AxisNow 只参与 DNS 解析，访客的 HTTPS 请求不经过它。它若故障，服务 CNAME 的解析保持最后一次同步的状态继续应答，访客照常到达各家边缘，只是期间不会发生新的故障切换，规则修改要等它恢复。它能看到的是你的配置、拨测结果和各家 API 返回的汇总指标，接触不到访客请求内容。

## 报错速查

配置过程卡住，多数报错都有现成答案，这张速查表先收好，下面逐个展开。

常见报错速查

## 裸域名

裸域名 example.com 能接入吗？不能。聚合边缘靠 CNAME 完成调度，而裸域名按 DNS 标准（RFC 1034）不能配 CNAME。有些 DNS 服务商的 CNAME flattening 能绕开，但解析由 DNS 服务商代做，调度层看不到访客的位置和运营商，按地区分流量会失准。做法是业务放 www 走多边缘，裸域 301 跳转到 www。

## 通配符

通配符域名支持吗？域名不支持，每个主机名单独添加。证书不受限，一张泛域名证书可以覆盖它们。

## 费用问题

到底哪里免费，哪里要钱？AxisNow 的聚合边缘控制台免费注册即可使用。各家边缘的流量费用由各家直接向你收取，Cloudflare 免费版依然免费，EdgeOne/ESA/自建 VPS 按它们自己的账单走，和 AxisNow 互不相干。

## 长期使用

社区优选域名能长期用吗？能用，但要想清楚。没有 SLA，维护者弃坑，你的选路跟着失效；入口地址不在 Cloudflare 官方分配范围内，条款边界有不确定性。我的建议是，演示、过渡、非关键业务用它，正式业务上自建节点或 EdgeOne/ESA。

## 解析报错

Error 1000 是怎么回事？回源时域名解析回了 Cloudflare 自己。通常是 cfsaas- 回源记录没就绪，或源站没按速查表适配，按解锁步骤的准备流程检查一遍。

## 握手报错

525 和 526 都是源站 TLS 握手的问题。525 是握手被源站拒绝，526 是 Full (strict) 模式下源站证书覆盖不了 cfsaas- 域名。按源站适配速查处理，补证书，或上 Origin CA 泛域名证书，或把 SSL 模式降到 Full。

## 522 报错

522 是回源连不上源站。常见于站点原本依赖占位 AAAA 记录（100::）、Worker 路由、或 R2 未接 Cloud Connector 的场景。解锁改变了回源路径，这些玩法需要按官方排错文档重新理一遍。

## 1014

1014 是 CNAME 跨账号被禁。典型是 R2 存储桶的直连域名被 CNAME 到别处，这类域名本来就不允许这么接。

## 建站平台

Cloudflare Pages 站点能用吗？Pages 的自定义域名不支持这套解锁，常规源站的站点可以。

## 怎么退场

切完不满意怎么退？先在控制台点「恢复记录」，把原始 DNS 记录写回，再走服务删除流程。注意千万别反过来，切换后直接在 Cloudflare 删 Custom Hostname，或绕过向导直接删服务，域名还指向服务 CNAME，会断站。

## 源站放行

源站只放行了 Cloudflare 的 IP 怎么办？把自建大陆节点的出口 IP 一并加进放行列表，不然大陆流量回源会被拒。

## 验证方法

怎么验证真的快了？itdog.cn 跑 HTTP 测速，切前切后各一次，看全国均值、各省市颜色，以及解析统计里应答 IP 的位置，几分钟出结果。

## 资源链接

本期用到的官方资料和工具都在这里。
1. [一键解锁 Cloudflare 聚合边缘（含工作原理、源站适配、排错三篇）](https://axisnow.io/zh/docs/multi-edge/getting-started/unlock-cloudflare)
2. [用例《Cloudflare 站点同时加速中国大陆与海外》](https://axisnow.io/zh/docs/multi-edge/use-cases/cloudflare-china-global)
3. [指南《AxisNow + Cloudflare 双 CDN 互备》](https://axisnow.io/zh/docs/guide/axisnow-cloudflare)
4. [指南《自建 CDN 并优化中国访问》](https://axisnow.io/zh/docs/guide/china-network-cdn)
5. [聚合边缘常见问题](https://axisnow.io/zh/docs/multi-edge/faq)
6. [ITDOG 大陆多地区测速](https://www.itdog.cn/http/)

## 写在最后

个人站长以前在 CDN 这件事上只有两个选项，全押一家，或者在 DNS 层手动捣腾优选。调度层免费化之后，组合权第一次到了小站长手里，海外交给谁、大陆交给谁、谁挂了切给谁，都是面板上的一条规则。你的站点要是也被大陆访客的转圈折磨过，照着入门篇配一遍，拿 ITDOG 的数字说话。

## 关注频道

以上就是本期全部内容，配的过程卡在哪，先翻常见问题那一节，大部分报错都有现成答案。欢迎关注短裤AI分享，我们下期见。

托管在 Cloudflare 上的站点，海外访客秒开、大陆访客转圈，这是免费套餐的结构性问题。本期拿一个真实站点完整演示解决办法：用 AxisNow 聚合边缘给域名接上智能调度，从接入、路由规则到前后测速，每一步都有真实操作截图。

实测数据：全网平均耗时从 3.672 秒降到 0.534 秒，中国联通从 5.443 秒降到 0.280 秒，失败探测点从 36 个降到 2 个。

本期你会看到：
- 为什么 Cloudflare 免费套餐对大陆访客慢（原理拆解）
- 两步接入：一键解锁 + 智能调度，全程不动源站、缓存和证书配置
- 用社区优选域名零成本演示，以及长期更稳的两条路子（自建大陆优化节点 / EdgeOne、ESA）
- 改造前后 ITDOG 全国测速对比与应答 IP 解析明细
- 常见报错速查（1000 / 525 / 526 / 522 / 1014）与完整退场方法

适合被大陆访问速度困扰的个人站长，照着做就能配完。配的过程卡在哪，先翻常见报错那一节。

更多图文教程看评论区置顶链接。

📎 本视频涉及资源：
- 一键解锁 Cloudflare 聚合边缘（含工作原理、源站适配、排错三篇）: https://axisnow.io/zh/docs/multi-edge/getting-started/unlock-cloudflare
- 用例《Cloudflare 站点同时加速中国大陆与海外》: https://axisnow.io/zh/docs/multi-edge/use-cases/cloudflare-china-global
- 指南《AxisNow + Cloudflare 双 CDN 互备》: https://axisnow.io/zh/docs/guide/axisnow-cloudflare
- 指南《自建 CDN 并优化中国访问》: https://axisnow.io/zh/docs/guide/china-network-cdn
- 聚合边缘常见问题: https://axisnow.io/zh/docs/multi-edge/faq
- ITDOG 大陆多地区测速: https://www.itdog.cn/http/

注意，相关视频中的内容，命令，脚本，代码，都在博客文章中会有 🔗https://869hr.uk

## 关注与资源

1. 微信讨论群：https://qr.869hr.uk/aitech
2. 超过100T资料总站网站：https://doc.869hr.uk
3. Telegram群聊：https://t.me/tgmShareAI
4. 微信公众号：搜“AI前沿的短裤哥”
5. 视频的文字博客(银行卡、手机号、VPS主机、IP测试等）：https://869hr.uk
6. 推特：https://x.com/gxjdian
7. Youtube：https://youtube.com/@gxjdian

8. 大坝的VPS优惠大超市｜VPS 优惠 · 低价年付 · 每日更新 https://vps.869hr.uk/

## 短信及语音接码平台

- https://hero-sms.com/?ref=357885
- https://smspva.com/?ref=1307601

## 白嫖流量

- 500M试用， 链接 https://ipfly.net/zh-cn/activity/GXJDIAN 优惠码 GXJDIAN ， 85 折优惠
- 200M试用，链接 https://dashboard.talordata.com/reg?inviter_code=gxjdian 优惠码GXJDIAN， 9 折优惠
- eSIM各国纯净IP流量：https://www.redex.vip/zh?partnerId=31

## VPS 主机推荐

- Claude用的丽萨主机： https://lisahost.com/aff.php?aff=9424
- 按流量VPS https://www.lycheeip.com/home/ip?affId=1AwYIQ7BW8
- 一年 10 美元的多年保底小鸡， https://clients.zgovps.com/?affid=1207
- 各种云主机，主打性价比 https://my.racknerd.com/aff.php?aff=15809
- 美国的vps，一年 70 美金搞活动，https://app.cloudcone.com/?ref=13794
- 一年 8.5 美金的美国家宽，稳定靠谱：https://www.webshare.io/?referral_code=55vpv6waorud

VPS DMIT
- https://www.dmit.io/aff.php?aff=21728

VPS VIRCS
- 家宽 落地机https://www.vircs.com/welcome?vcd=61a4aae4
- 家宽IP链接：https://ipfly.net/activity/OE5TWVlUUEI6TFZKOVhYQzM5NQ==
- 住宅VPS链接：https://www.voyracloud.com/?ref_code=5ZG4FHL8

## 账号、礼品卡与 AI 产品充值

- https://accytbgxjdian.acceboy.com/
- https://universalbus.cn/?s=bvDplWi2fZ
- https://www.gamsgo.com/partner/jGh24

## eSIM 与支付卡推荐

1. Wise免出国极速开户全教程（身份证+国内手机号即可，完美平替香港卡！）https://youtu.be/AL8cOn49xG8 （申请链接https://wise.com/invite/ihpc/lizhiw12 推荐码：lizhiw12）
2. YiKa虚拟卡实操开卡教程，不需KYC，一个邮箱开50张卡，订阅ChatGPT/Claude/推特蓝V出海必备 https://youtu.be/XaLeXKu4PTM
1. 三家eSIM 让国产手机秒变eSIM手机，全方面优缺点对比及开户链接🔗 https://s.869hr.uk/mcc
2. eSIM 9eSIM打 9 折（优惠码：maq）注册及购买链接 https://www.9esim.com/?coupon=maq
3. eSIM ESTK打 9 折（优惠码：GXJDIAN）注册及购买链接 https://store.estk.me/zh?aid=16007
4. eSIM XeSIM打 9 折（推荐码：gxjdian）注册及购买链接 https://xesim.cc/?DIST=RE5FHg==
5. eSIM卡免手机保号收发短信！几十块大疆4G模块爆改移远EC25，Mac UTM一键部署VoHive完整教程 https://youtu.be/PZRkoggXFco
6. 国行iPhone秒变eSIM！Xesim卡手把手喂饭教程，出国留学旅行必备 https://youtu.be/Mhd2KR8Ydo4

## YouTube 播放列表

- 美国云居民系列专辑 https://www.youtube.com/playlist?list=PLZ3bI9CowsE8
- AI产品&技术系列专辑 https://www.youtube.com/playlist?list=PLpBi3Wpk7OYinOdd8WbQ_gbuSVMNgBLlI
- 出海收款、付款、银行卡、虚拟卡系列专辑 https://www.youtube.com/playlist?list=PLpBi3Wpk7OYjEzCOqJh5ojUt8IQm6kYUW
- 出海手机号系列专辑 https://www.youtube.com/playlist?list=PLpBi3Wpk7OYjukvk0xcEupXpgNaObcY-G
- 出海网络搭建系列专辑 https://www.youtube.com/playlist?list=PLpBi3Wpk7OYh3kMT-egNWr8Bba0jdyttw
- 出海VPS系列专辑 https://www.youtube.com/playlist?list=PLpBi3Wpk7OYjYV-Mz64Bzv3FxADmyKcsC

## 参考链接

- [YouTube视频原地址](https://www.youtube.com/watch?v=lQVbAw-z42E)

---

## 相关推荐

- [2026最新免费域名！免绑信用卡，初始给10年还可无限续期，手把手教你托管Cloudflare全流程](https://869hr.uk/2026/tech/2026freedomaincard-10-cloudflare/)
- [永久免费域名注册绑定全攻略🌐 无需信用卡，完美挂靠Cloudflare，建站/搭节点必备，且可商业化！(一个邮箱白嫖6个) | 零基础喂饭教程](https://869hr.uk/2026/tutorial/free-domain-cloudflare-tutorial/)
- [只需1分钟注册永久免费域名！有邮箱即可，不需绑卡，1个邮箱可得到2个域名，且可托管Cloudflare](https://869hr.uk/2026/tech/cloudflare-1-register-free-domain-card-2/)

---

来源与反馈：[M. 的博客](https://869hr.uk) · [文章原页](https://869hr.uk/2026/tech/cloudflare-china-accel/)
