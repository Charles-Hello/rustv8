# rustv8

## 概括

回头看了下我之前开了一些ast，js逆向课，不过现在都很久且的事情了，庆幸自己努力过，奋斗过。如今ai时代，我觉得已经完全不需要开课了，且不需要听所谓的课了，真的羡慕，自己自学完全可以胜任各种知识，学员相对于问我，直接问模型会更加准确且有效且高效率。我目前的想法是完成一份伟大的作品，需要一些志同道合的伙伴，更需要资金，我会持续更新内部版本，做到最好，毕竟我自己也在用。不是浏览器但是胜似浏览器。

## 一些思考，感悟

不知不觉已经过去了一年了，说说目前的web的逆向之前和现在的思考吧，之前靠着简单补环境去跑对应的网站，ast去拿还原对应的源码，去跟安全厂商硬碰硬纯算，越发感觉力不从心，几天弄ali，几周干瑞数，想想都累，不如现在几个小时直接过，没有任何的顾虑，头发也少掉点。

于是我下定决定去开发个rustv8补环境框架，面向客户采用的是rust去计算各种库，调度，完成渲染、魔改node+修改底层(v8)做引擎，掩盖node的环境+curl_cffi网络层传输+大量的cpp的插件形式的去提供源码层级给底层js去打辅助能够做到秒杀国内外全部的站点，内测了几个月，把全部站点攻破，所以啊。补环境好啊，得学啊，得玩啊。

怀念着之前折腾ali，shape，5s盾方案得拿ast反混淆，反编译jsvmp，就脑瓜疼，每反一层混淆都得替换浏览器去跑一遍看看是否成功，跑通才能验证自己ast还原是有效的，绝对不是单单是年纪大了的原因，厂商的反制手段也越来越激烈，比如各种检测cdp，检测替换后的js的长度，源码有没有被修改，有些安全产品，已经做到了每周更新，甚至每天不同样，虽然ast的字段是一致的，但是各种的变量名是随机的，比如之前折腾的aliv2，v3每次更新的密钥不一样，瑞数也是等等国内外大厂的作品，

往后的想：即使你今天弄了这个版本，明天就会变了另外一个版本，这仅仅修改变量名伪装更新版本是其次，有些例如这种"login","p","data"的参数名是随机的话，厂商不再强调独立的字段名。"login"====>完全可以为"xsadsadsdasd33a"等等一些随机数作为参数，你如果弄纯算的话，它完全可以在xhr阶段做个jsvmp的处理，传参完全不可见，这样加上js每次都变，你就完全摸不着头脑了，

好了，这下你会说我想使用ast去操作，即便你能采用ast摸到第一天的参数名，第二天我厂商ast混淆的顺序变化下，你ast得更新吧？ast更新完了之后，你ast的解析得混淆代码吧？那如果我假设做到每次请求你都利用ast解析参数的话，那么你ast执行的效率高吗？几秒钟才解析找到参数？那样的话速度得不偿失，甚至你cpu都处理不过来，更别提后续通过，并发，

所以啊，补环境得学啊。

好了说了这么多，我是觉得未来站点的安全这个肯定大变样，肯定是往jsvmp去发展，甚至每次请求都能给你变个样，参数什么的，都是未知的。并不是说纯算不好，纯算当前快，那么快的代价是什么呢？多思考下

## rustv8介绍

目前我的产品叫：rustv8

测试开发环境是ubuntu；

原理是利用rust去配合独立计算，渲染调度、魔改node+修改底层(v8)做引擎，魔改node的环境(去除node指纹)+curl_cffi网络层传输+大量的cpp的插件形式的去提供源码层级给底层js去打辅助，能够做到秒杀国内外全部的站点，这样的话，就可以解决你无需ast了，直接扔js，网站，直接就可以跑起来。

我目前测试了很多站点，国内国外的安全厂商基本全部测完了，环境是完美的，没有问题，性能也做了很多benchmark测试，无渲染的速度，5s盾3-4s左右，kasada 1s 左右，px3 2-3s左右，基本剩下的是cpu的执行的效率的问题了和 ip带宽链接效率质量速度，剩下的基本是是几百ms就能完成的了，单并发不够，你完全可以多并发，这个仅仅只需要关注cpu能否顶的住了，

测了无数的站点，无数的安全产品，国外的全部盾，akamai，kasada，5s 盾，castle token(x写列)，reese84，px3，datadome，shape,hcaptcha,recaptchav3，v2，arkose，各种站点，ins，facebook，muse，谷歌，微软，亚马逊，星巴克，特物等等全部知名大厂，

国内的全部，各种盾，jsvmp盾(得物)，阿里234，v2，v3等等各种版本，腾讯防水，天御，易盾，瑞数，伪5s盾，国密，cctv级别的wasm，荔枝网的wasm，h5st，webdid，快手，抖音，百度，拼多多，boss，等等全部完成，多tls指纹跟随ua去改动。

先说下成果吧。补环境框架就是好了，得学啊，你很难想象一个下午，20个站的的速度。

## 介绍rustv8渲染的控制台的各个板块

### 抓包接口

看看实图，这个是渲染版本的，采用rust去渲染，左侧有环境指纹可以设置，下方是站点经过curl_cffi的包，可以复制curl，查看每个包的参数，界面跟reqabale差不多，不仅仅是抓包，可以看到可以很多操作，复制curl等等，查看包，

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202165532821.png)

### cookie 管理

凭证cookie收到的时间，得到的过程是哪个js请求得到

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202165756078.png)

### 导航log追踪

导航执行日志，能够明确知道整个站点到底干什么，操作了什么，内嵌了iframe还是跨域等等其他操作

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202165832258.png)

### 执行控制台

控制台能够输出js代码，实时掌握你的环境到底是如何的

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202170243471.png)

### 内存存储管理

能够拿到cookie，清空存储等等操作

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202170337389.png)

### 指纹配置

介绍完控制台，我们查看指纹的操作

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202170437171.png)

目前指纹是配置好了，刷新tab即可做到刷新即可简单效果，这个不是浏览器，随便切换，无需重启，全程内存传递，最快速，快直观的知道自己操作了什么，内含10个国家的，随机时候即可做到tls、屏幕、cpu核算、位置、内存、堆栈、网络连接，canvas，音频，字体、触摸点，时区，脚本堆上限，实时通信地址webrtc等等各种各样的指纹，全部可以自定义，自己配置，tls是随curl_cffi配置的chromium 的操作ua，切换ua的时候，全程指纹跟随，请求头，header都得匹配完美，有edge，chromium，brave。

所以非常全，我并发测了很多非常稳，哪个站点检测哪些指纹，改改就知道哪些出了问题。

## 成品展示：

检验成果就最好的是拿它来逆向，补环境，实战各个网站检测难度，检测通过即可。下面是部分大的站点展示，所看即所得，渲染的目标就是轻轻松松的知道自己补环境协议到底哪些站可以过，哪些站不行，非常直接，有了gui之后你完全可以快速知道，点点点，是的，gui过了，无渲染肯定过，直接校验非常快，精准，毕竟我写了可以开或者关渲染。

### Akamai

akamai检测（tls指纹）

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202170938753.png)

### Microsoft

微软登录，outlook，hotmail注册(涉及px3，arkose)甚至直接调用拿到window的密钥管理器

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/e6507c5828d3007dc077f63b0b2f9709.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/32b41ff72dd39546b31f546bd90824cb.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190954455.png)

### Google

Google登录、注册、邮箱收发，授权登录，调用Google协议

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/587e8c063e60d0736d30f1dd6c463e64.jpg)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190441727.png)

### X

x的注册、登录(涉及 castle token)

castle 不过的话，控件会没有响应

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202171709923.png)

### Zhihu

知乎login

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202171831819.png)

### Amazon

亚马逊的注册

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202171859062.png)

### DataDome

datadome无感

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190811866.png)

### hCaptcha

hcaptcha的验证 涉及很多站，claude的注册，steam的注册等等

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202172104706.png)

### ChatGPT and Claude

ChatGPT登录注册接码、claude注册不难的，绑卡协议，难得是伪装china

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202172155008.png)
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202191918000.png)
看我fuck claude

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202172256438.png)

### 5s盾

5s盾，这个分为三种，一种是无感的，一种是自动点击，一种点击跳转，难点是iframe，跨越，各种堆栈报错，不难的

还有8个worker同时计算，时序，资源加载时序，pow的计算速度

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202172644679.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/img_7d1130bbac05e65e.png)

### 视频 涉及wasm加密

各种国内外的媒体直播下载

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202173332740.png)

## Fingerprint 检测校验

搜刮各种检测指纹站点完全跟chromium模拟的一致，所看即所得，你完全知道自己补环境框架到底能力去到哪里

各种指纹、tls校验查看，涵盖了20多个指纹站点，检测bot检测devtool，dns检测，webrtc，全程都得一样，

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190542689.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190628291.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202190654325.png)

## 站点展示

好了，基本展示完了，剩下的是已经pass的站点的展示，太多成品，看下面图：

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202185655810.png)

总共63多个个check，涵盖了各种国内国外各种大厂站点注册，login，验证码校验，足以证明框架的环境已经足够好了。

## 附赠魔改浏览器辅助 rustv8框架

开发rustv8的基础少不了环境校对，我编译了chromium级别的魔改hook浏览器配套使用，能够hook各种的api的使用，调度，以及iframe，worker等等复杂环境全部捕获，有v8级别的各种方法，全部hook，这样的话，就可以轻松知道这个站到底检测了哪些指纹，把trace日志，跟我们rustv8执行链路对比就可以知道哪些不足，完善框架，弥补缺点，毕竟chromium是非常大的，知识点是非常多的。

目前我交付的全部通杀版本，环境足够完美，所以对比这种最基本上这个步骤可以省略了，但是可以根据对应的站点，检测对应的值，根据对应站点的检测的对应的指纹突破完成并发。

v8调用非常夸张，日志非常大，有时候聪明的ai模型直接根据日志去还原算法，不过目前我还是用它来看指纹多一点，毕竟这个对于站点并发非常关键。
worker，iframe，跨域，wasm，postMessage 等等全部api输出下来，一清二楚，他走到哪里，走了多少步，日志都一清二楚。
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202175153517.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202192138280.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202192239584.png)


## 关于对接调用
非常简单，直接几百行就能完成整个站点，不需要思考，不懂的我也写了大量的注释和README和迁移和skill，辅助，目前稳定使用池子里面的opu5.5，fable5-2，astra 6 去操作，简简单单的提示词skill，即便是足够弱智的模型给他也能复刻某些站点，因为实在对接的非常少了，后续给他就行，完全不用担心safe cyber的限制，因为它了解的非常少且无需担心，极其被信任的哈哈哈哈哈哈，框架足够完美了，他也不会这么怀疑我们干瞎操作的。
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261202193233052.png)


## 最后
选择一个行业就得接受事实，接受平庸，接受演变，深耕这行，做到最强。敢于质疑，敢于推翻之前的纯算的思路，考虑未来，考虑稳定性。现在赚点奶粉钱维持生活，希望有大厂能够包养或者大佬也行。


## 联系方式（如果想了解上述补环境内部框架源码可以联系我）

- **QQ群**: 625288193
- **QQ**: 1140601003
- **微信**: a1140601003
- **微信公众号**: Py学习日记
- **知识星球**: 逆向学习
- **b站**: <https://space.bilibili.com/383977952>
- **推荐记得找我哈！**
- **欢迎大佬一起技术合作！**






### 逆向交流群

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202505151817562.png)




kasada 始祖鸟 购物车 

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/5ad170367118b5887f51797632342209.png)


ali 140
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223092937428.png)



castle token  x 注册登录 
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223092957321.png)


瑞数 全部
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093012744.png)



alix5sec

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093037864.png)


航司 akamai

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093052345.png)


aws 通用

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093112658.png)
 

shape  西南航空首页搜索、login   星巴克login  
![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093129348.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093146819.png)

谷歌v3 

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/20261223093215608.png)



## Archive

下面已经过时了：

### 想法

我开了个知识星球，把部分成品都放到了里面，有需要的小伙伴可以自行去取，固定瑞数调试，chrome控制台检测，jd的参数，阿里bxet纯算、快手滑块，Pdd—Anti，ikuai，b站login之-极验3文字，某音ab，瑞数456vmp补环境、各种网站检测原理，风控环境等等，主要是某些大佬加我问成品、思路，很多人都打着白嫖的手段去加我好友为目的，问完基本就以后没有任何的交集，这样的交好友雀氏没有任何意义。

不如我直接开个星球，里面直接放我逆向的成品以及逆向的思路，这样大家各取所需，我也有点收益，意义更明确点，免得浪费大家的时间。

星球如果你们遇到了什么问题的话，也可以直接提出来，我肯定以我最大的能力去回答，后续的话，随着知识星球的作品越来越多，涨价是必然的。

至于一些没有特殊难点的站或app，我会直接把思路以及成品到星球里面，同时也欢迎各位大佬的技术合作，有技术，有想法的一起交流成长。星球不定时进行技术直播。星球有讲大厂大战还原混淆，秒杀纯算补环境

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202404151601055.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202404151613071.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202404151603117.png)

akamai_abck_sensor，cctv，广东荔枝网gdtv ，wasm全秒杀了。

![cctv](images/cctv.png)

mtsig，aws-token，dingxiang,boss_zptoken,

### Mini Program DevTools

小程序 f12 devtool

```json
{
  "Version": 19895,
  "LoadStartHookOffset": "0x25CE270",
  "CDPFilterHookOffset": "0x30A9330",
  "SceneOffsets": [64, 1472, 8, 1408, 16, 456]
}
```

recaptchav2、v3、cf、231纯算x82y 普通缺口水果九宫格连线都可以，支持高并发

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202410171504769.png)

### Browser Customization

魔改浏览器过cdp检测

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202410171506128.png)

魔改debugger的chromium源码，无视原有debugger且安全过掉debugger检测点，利用新名字debuggerpro去替换debugger触发暂停调试,通杀全网devtool检测，过全部devtool检测

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202509171014816.png)

![](https://demo-1305722691.cos.ap-nanjing.myqcloud.com/imgs/202509171015271.png)

> 下面有成品，可需要的联系！

### 阿里140

![alt text](images/image-25.png)

#### 阿里x82y-234水果、缺口、九宫、普通、连线算法

![alt text](images/image-17.png)

![alt text](images/image-14.png)

### 以下是瑞数全站6vmp、6.5vmp纯算、补的并发秒杀结果+vmp还原解释器

#### 王海

![Alt text](images/image-1.png)

#### 专利

![Alt text](images/image-2.png)

#### 药监局

![Alt text](images/image-3.png)

### 最全cpp类框架dom、bom补环境框架秒杀

#### 腾讯全套aid验证码协议+模型

![Alt text](images/image-4.png)

![alt text](images/image-16.png)

![alt text](images/image-15.png)

#### 抖音、巨量、头条，x-bogus,a-bogus

![Alt text](images/image-6.png)

#### 小红书xs,xs-common全部参数

![Alt text](images/image-5.png)

![Alt text](images/image-7.png)

### 整套算法-java-springboot

#### 京东登录wskey算法(app端)

![Alt text](images/image-13.png)

#### 京东登录m端算法获取cookie+server

![Alt text](images/image-9.png)

#### 京粉转返利链接 python代码纯算

![Alt text](images/image-10.png)

![Alt text](images/image-11.png)

#### 京东h5st 最新 纯算 +补环境+vmp还原解释器

![alt text](images/image-21.png)

#### 快手web+激活did 滑块登录百分之95通过率（过风控拿数据）

![img.png](images/img.png)

#### 易盾全套算法+模型识别

![alt text](images/image-22.png)

![alt text](images/image-23.png)

#### 拼多多，pdd商家店的a开头全部参数通杀过风控

![alt text](images/image-18.png)

![alt text](images/image-20.png)

#### boss直聘 最新zp_token 纯算+补

![alt text](images/image-24.png)
