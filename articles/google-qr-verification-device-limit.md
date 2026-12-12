# 谷歌扫码验证次数过多的多种解决办法｜YouTube应用扫码/降级插件/换亚太节点

谷歌扫码验证提示设备使用次数过多时，本文记录 YouTube 应用扫码、查看短信验证选项及更换网络的实测，并提供脱敏截图。

> 完整图文与持续更新版本：[谷歌扫码验证次数过多的多种解决办法｜YouTube应用扫码/降级插件/换亚太节点](https://869hr.uk/2026/tech/google-qr-verification-device-limit/)

## 内容信息

- 原文：https://869hr.uk/2026/tech/google-qr-verification-device-limit/
- 更新：2026-12-12
- 分类：技术
- 专题：技术
- 关键词：谷歌扫码验证、谷歌验证次数过多、Google身份验证、二维码验证、Antigravity登录
- 视频：https://www.youtube.com/watch?v=yqPq7nlM7Xs
- 系列：[基础软件与效率工具](../series/software-and-tools.md)

## 正文

<!-- 文章摘要 -->
> 
谷歌扫码验证提示设备使用次数过多时，先以登录页实际提供的验证方式为准。本文记录一次实测，并展示脱敏后的验证界面。

## 视频教程

<div class="video-container">[在 YouTube 观看视频](https://www.youtube.com/watch?v=yqPq7nlM7Xs)</div>

## 视频介绍

本视频由 短裤AI分享 制作，时长约 5 分钟。

## 本期重点

登录 Antigravity、Gemini CLI 或谷歌云控制台时，页面可能提示「您用来扫描二维码的设备用于验证的次数过多」。这期记录了三个实际尝试过的方向：用 YouTube 应用配合手机扫码、查看页面提供的短信验证选项，以及更换网络后重试。选项会随账号和页面变化，不能保证每种方法都可用。

## 用手机应用扫码

先在手机上安装 YouTube，并登录自己的 Google 账号。电脑打开验证页面后，用手机自带相机扫描页面上的二维码，按手机提示继续。iPhone 在实测中跳转到了 YouTube；搭载 Google 服务的安卓手机也可先用原生相机尝试。若页面继续提示超限，改看页面是否提供其他验证方式。

## 查看短信验证选项

本期实测中，电脑连接香港网络后，页面提供了另一种验证路径。视频中演示了如何在浏览器网络面板识别短信请求。本文不附原始验证二维码、入口地址和请求参数；请勿把仍有效的二维码上传到第三方网站，也不要转发解码结果。

![脱敏实拍：左侧是 Google 的跨设备提示，右侧是开发者工具，请求列表及详情已遮盖。](https://869hr.uk/images/google-qr-verify-yqpq7nlm7xs/request.png)

如果自己的验证页面明确要求发送短信，以该页面显示的收件人和内容为准。不要照抄他人的号码或验证短信。下图只展示手机短信界面和送达状态，号码和完整校验内容已遮盖。

![脱敏实拍：手机端的短信送达界面，收件号码及校验内容均已遮盖。](https://869hr.uk/images/google-qr-verify-yqpq7nlm7xs/sms.png)

发送后返回原来的浏览器验证页查看结果。本期页面返回了「身份验证成功」，并列出 Gemini Code Assist、Cloud Code、Gemini CLI 和 Antigravity；这只是该次验证的结果。

![实拍：Google 身份验证成功页面和已获授权的产品列表。](https://869hr.uk/images/google-qr-verify-yqpq7nlm7xs/success.png)

## 插件入口与其他网络

视频也记录了在 [Google Cloud 控制台](https://console.cloud.google.com/) 打开 Cloud Shell、查看 Verify 入口的过程，并介绍了一个第三方浏览器扩展。该扩展并非 Google 官方工具；在账号验证页安装或启用第三方扩展前，应先确认来源及权限。不能确认时，优先使用页面给出的其他验证方式。

若当前网络反复超限，可以重新打开验证页，确认是否提供其他选项。视频记录了香港、新加坡和日本网络的尝试，不代表特定地区一定能通过验证。

## 本期资料

- [Google Cloud 控制台](https://console.cloud.google.com/)
- [谷歌二维码短信降级插件的源码仓库](https://github.com/havenicec/google-qr-sms-helper)
- [草料二维码解码工具](https://cli.im/deqr)：视频中提到的第三方工具，仅用非敏感示例测试。

## 相关推荐

- [Google 账号换国家或地区：关联地区申请、Play 商店与付款资料的区别](https://869hr.uk/2025/tutorial/google-change-country-area/)
- [Gemini Pro 学生权益被取消后，真实在读学生如何合规申诉](https://869hr.uk/2026/tech/gemini-pro-student-appeal-legitimate-checklist/)

## 视频章节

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

- [YouTube视频原地址](https://www.youtube.com/watch?v=yqPq7nlM7Xs)

---

---

来源与反馈：[M. 的博客](https://869hr.uk) · [文章原页](https://869hr.uk/2026/tech/google-qr-verification-device-limit/)
