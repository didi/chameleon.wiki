
> 历经近20个月打磨，滴滴跨端解决方案 Chameleon 终于开源了 (https://didi.github.io/chameleon/) ，真正专注于让一套代码运行多端。

## 小程序大行其道
中国互联网络信息中心（CNNIC）发布的《中国互联网络发展状况统计报告》显示，截至2018年6月，我国网民规模达8.02亿人。微信月活10亿月活（超过网民数量，用户多个账号？）、支付宝4亿月活、百度3.3亿月活；2018Q3 中国Android手机占智能手机超过80%；无论是BAT还是Android快应用都是中国互联网用户的真正用户入口，作为小型互联网公司都希望能搭上小程序的风口，从而蹭一波流量。
计算机技术历史发展告诉我们，每一种新技术出现都会经历“各自为政”的阶段，小程序技术也不例外，微信小程序作为首创者，虽然其他小程序都在技术实现原理、接口设计刻意模仿，但是作为一线开发者面对同样的应用实现往往需要重复开发、测试，从前1单位的工作量变成了N单位的工作量。
滴滴的研发工程师是其中最显著的“受害者”之一，滴滴出行在微信钱包、支付宝、Android快应用都有相关入口，用户流量占比不低。

各类小程序已经能覆盖中国所有网民

|    |中国网民|微信|支付宝|百度|Android|
|:--:|:--:|:--:|:--:|:--:|:--:|
|平台日活|8.02亿人|10亿（多个手机账号？）|4亿|3.3亿|约6亿|
|小程序||小程序|蚂蚁金服小程序|智能小程序|快应用|

	
## 原生跨端方案
从Facebook在2013年开源react，这个项目本身也越滚越大，从最早的Web UI引擎衍生的 React Native 项目，目标更是宏伟。

Vue.js于2014年左右发布，逆流而上占据了大量用户群体，2016阿里巴巴也基于发布了weex项目可以用vue编写Native APP。

Google 在2018年末正式发布面向未来的跨Android、iOS端 Flutter 1.0.0 ，作为面向未来的跨端框架，前景一片光明。

## 解决方案
虽然不同各端框架环境千变万化，无论各类小程序、Weex、React-Native、Flutter、快应用，它们万变不离其宗的是 MVVM 架构设计思想。

Chameleon 希望既能用一套代码完成所有端需求，将相同的业务逻辑完成收敛到同一层系统里面，又不会因为项目的抽象一致导致可维护性变差。

![mvvm](https://static.didialift.com/pinche/gift/resource/image2018-12-2516_11_4-5ca87731457e414fe8f22ba516e1371a.png)

**让MVVM跨端环境大统一**：以各个跨端技术（Weex、React-Native、WebView/浏览器、Flutter）和产品业务(微信小程序、快应用、支付宝小程序、百度智能小程序、今日头条小程序、其他各类小程序)的共同技术特点——MVVM架构设计， 以统一MVVM跨端架构平台为目标的程序语言框架Chameleon（任意使用MVVM架构设计的终端，都能以Chameleon开发并运行）。

View: Chameleon SDK包括各类小程序、web端、客户端（React-Native、Weex、Flutter），目前支持微信小程序、Web、Weex三类，后续支持更多MVVM为标准的端。

Viwe Model：CML（Chameleon Markup Language）是框架设计的一套标签语言，结合基础组件、事件系统、数据绑定，可以构建出页面的结构。同时为了降低学习成本支持类Vue Template.

Model: 使用JavaScript语言，很大程度是优点显著如学习成本低、天生具备跨端属性、虚拟机（V8、JavaScriptCore）和各方向组件建设较好、生态活跃。同时提供大量基础统一API接口。
 

## 久经考验
2017年时微信小程序发布，滴滴作为白名单用户首先开始尝试接入。这时候我们专门成立了一个1、2人的小项目组，完成一个名为MPV的项目，一期目标是“不影响用户发挥，不依赖框架方的原则性实现一套代码运行web和微信小程序”。

MPV研发完成后，在多个项目实践中，确实完成了超过90%代码重用，总体上开发效率和测试效率都有了明显提升，同时暴露出更多问题，在MPV的实践积累下，有了一定的底气和把握，后续的规划更加明确。

- 可维护性问题，没有隔离公用代码和各端差异代码。
- 方向选择错误，MPV使用了小程序语法标准（小程序的生命周期、API接口等），导致用户使用上无法清晰理解使用规范。

- 各端周边小型差异点太多
- 模板DSL语法不规范
- 2端界面效果不一致

- 多端调试成本高
- 工程化建设落后
- 不能直接使用各端已有生态组件，即缺乏标准规范接入某个端已有开源组件。

2018年4月我们把跨端项目规模进一步扩大，跨N端的解决方案命名为Chameleon/kəˈmiːlɪən/，简写CML，中文名卡梅龙；中文意思变色龙，意味着就像变色龙一样能适应不同环境的跨端整体解决方案。

Chameleon在MPV的实践积累下，不仅解决了遇到的各种可维护性问题，后续的规划更加明确，目标真正专注于让一套代码运行多端，提供标准的MVVM模式统一各类终端。

经过一年数十位前端开发人员在上百页面中的实践经验积累，在本周正式灰度开源：https://beatles-chameleon.github.io/

## 使用举例

### 易用性好
一套代码运行多端理念，被人挑战最多的如何保证易用性。

- 一致性，多端实现效果一致
- 简洁性，各端开发定制化空间大，且公用代码不会混杂某端代码
- 性能好，不能增加产出文件包大小
- 开发快，整体开发流程要高效

<table cellspacing="0" border="1">
	<colgroup width="107"></colgroup>
	<colgroup width="177"></colgroup>
	<colgroup span="2" width="107"></colgroup>
	<colgroup width="459"></colgroup>
	<colgroup width="381"></colgroup>
	<colgroup span="2" width="107"></colgroup>
	<tr>
		<td height="21" align="left" valign=top><font><br></font></td>
		<td colspan=3 align="left" valign=top><font face="DejaVu Sans">开发快</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">简洁性（各端开发定制化空间大） </font></td>
		<td align="left" valign=top><font face="DejaVu Sans">性能好</font></td>
		<td colspan=2 align="left" valign=top><font face="DejaVu Sans">一致性</font></td>
		</tr>
	<tr>
		<td height="21" align="left" valign=top><font face="DejaVu Sans">关键词</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">工程化开发</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">项目级统一</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">组件级统一</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">多态协议</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">产出资源包大小，只保留单端代码</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">语法检查</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">多端一致性还原</font></td>
	</tr>
	<tr>
		<td height="545" align="left" valign=top><font face="DejaVu Sans">描述</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">收集最优秀的工程化功能： 多种数据Mock、资源定位、代理调试、LivereLoad等，<br><br>CML不用仅仅是跨端，更能帮助开发者高效开发单个端。</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">当多个端整个业务高度一致时，<br><br>能用一套项目代码运行多端</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">已经用原生小程序开发代码，已经用vue开发的web页面，2者有重复开发组件如登录、支付、分享；把这些组件使用Chameleon开发：<br><br>导出成小程序原生代码/vue组件，放在各个项目里面使用<br>安装webpack插件，在普通项目中直接安装该Chameleon组件并使用</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">多态协议可用于多级，用户自由切换，由上至下：方法级、组件级、页面级、应用级</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">编译阶段将会只保留要导出的部分代码，内置组件和API按需打包</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">为了保障各个端实现效果一致，不用挨个调试各端，保存时做语法检查，暴露潜在问题。</font></td>
		<td align="left" valign=top><font face="DejaVu Sans">在编译、runtime层大量工作保障实现效果一致</font></td>
	</tr>
</table>
 

### 多态协议
多端合并后各端差异化实现在所难免，一开始是差异化代码和业务逻辑混杂在一起。这就尴尬了，如果你觉得以上不复杂，假设有4、5个端呢，业务逻辑掺杂跨端逻辑，产品逻辑别打断，可读性差，需求变更，牵一发动全身，每个端都要测试，跨端代码效率变得适得其反。

下图各端差异化代码也何物逻辑混合在一起

![](https://static.didialift.com/pinche/gift/resource/image2018-12-1223_32_38-585fc2df84c82441a5ea9a92c97d4c1b.png)
 

 多态协议设计的灵感来自于Apache Thrift - 可伸缩的跨语言服务开发框架，本质上跨端也属于跨语言。它能让Chameleon开发者快速接入各个客户端底层功能或者差异化业务实现，避免可读性差、可维护性差的问题。

多态协议通过定义标准接口(interface)，各端模块各自独立实现，编译时和运行时对实现的接口输入输出做检查。

主要2个目标：

- 保障多端可维护性
- 编译时拆分多端代码

当用户按照标准规范扩展个别产品效果多端不一致或特定底层能力多端不一致的的功能时，多态协议可以有效隔离公用代码和各端差异代码，保证”河水不犯井水“。

![](https://static.didialift.com/pinche/gift/resource/image2018-12-1313_37_24-c6ba2464f9dd44ea3fa846e74495519d.png)


举例：当你像开发一个图表功能组件时，可能用到 echarts ：

1、在项目中分别按照web版本 npm install echarts 和微信版本下载相关文件

2、然后定义一个多态组件 charts 

3、在 charts/charts.interface 定义该组件的输入和输出

 4、分别在 charts/charts.wx.cml 和 charts/charts.web.cml 里面调用微信版本（可使用微信小程序组件文件夹）和web版本(可调用.vue后缀文件）

 5、最后就能在项目中使用该组件

 产出包里面只包含该组件其中一端的代码；因输入输出的限制，该组件调用上完全一致，不用根据某端做特殊逻辑处理 

 你可以将该echart多态组件单独放置在一个仓库里面单独维护并发布；其他人无需关系内部细节，直接npm install echart即可使用。

### 学习成本低
VM层的CML语法是关联视图层和逻辑层的抽象DSL，其有学习成本问题是被热心很多帮助我们的同学提的最多建议，本身其CML学习成本已经非常低，无非是数据双向绑定、事件绑定、组件树、条件语句、循环遍历等等。

一开始我们是拒绝的，后来综合考虑之下，还是妥协支持了类vue语法，让开发者更快上手CML。

### 渐进式接入
很多人已经开发小程序了，又不愿意大多阔斧重新改造，也希望使用CML？当然可以，2种方式使用CML：
 
|说明或类型|整个项目使用CML|公用组件使用CML|
|:--:|:--:|:--:|
|举例|首页、详情页、订单|分享组件、支付组件、地图组件、picker组件|
|关系图|<img src="https://static.didialift.com/pinche/gift/resource/image2019-1-1515_15_27-97d2a328766433e53278b44729cf3e1b.png" width="120px">|<img src="https://static.didialift.com/pinche/gift/resource/image2019-1-1420_4_7-48acebc696adda46eb8141928a083375.png" width="120px">|
|说明|业务层需求在各端环境高度类似，原本需要针对不同端重复开发、重复测试，那么使用Chameleon将整个项目”从上至下“都用一套代码运行。|原本公用组件需要重复开发、重复测试，使用一套代码开发公用组件，各个端可以直接使用公用组件|
 

## 业内对比
业内其他框架和我们的目标不一样，我们是希望真正一套代码运行多端，而其他框架无非是“某个小程序语法增强”或者“推广某个框架写小程序”，但却是有重合点，列举一下功能对比：

<table cellspacing="0" border="1">
	<colgroup width="107"></colgroup>
	<colgroup width="488"></colgroup>
	<colgroup span="6" width="107"></colgroup>
	<colgroup width="354"></colgroup>
	<colgroup width="308"></colgroup>
	<tr>
		<td height="37" align="left" valign=top><font face="Arial" ><br></font></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >常规功能（模板、数据管理、组件构成）</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >统一性</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >差异化</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >工程化扩展</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >语法检查</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >各端组件导入强规范</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >组件导出</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >框架设计特点</font></b></td>
		<td align="left" valign=top><b><font face="DejaVu Sans" >Native端配套SDK</font></b></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="Arial" >CML</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >CML/VUE、VUEX、单文</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >路由、项目、页面、组件、API、尺寸单位等各端使用一致</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >多态协议隔离差异化</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >本地调试服务、多类数据Mock线上代理调试</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >全面检查，提升开发效率</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >有</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >有</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >一套代码运行多端</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >有</font></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="Arial" >Mpvue</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >&nbsp;Vue、Vuex、单文件</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >仅支持微信小程序，不存在统一性</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >环境变量判断混合差异化</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >本地调试服务</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >某个小程序语法增强：用vue写小程序</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无（目标不一样）</font></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="Arial" >Taro</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >JSX、redux、单文件</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >react框架、微信小程序组件、微信小程序API，告知用户差异，用户按端兼容性调用</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >环境变量判断混合差异化</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >本地调试服务</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >推广某个框架写小程序：用react写小程序</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="Arial" >weex</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >VUE、VUEX、单文件</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >vue框架、weex组件、weex API多端一致（只支持web+native）</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >环境变量判断混合差异化</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >本地调试服务</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >一套代码运行web和native端</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >有</font></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="Arial" >wepy</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >VUE、VUEX、单文件</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >仅支持微信小程序，不存在统一性</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >仅支持微信小程序，不存在差异性</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >本地调试服务</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >小程序语法增强：让小程序支持组件化开发的框架</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无（目标不一样）</font></td>
	</tr>
	<tr>
		<td height="24" align="left" valign=top><font face="DejaVu Sans" >各类原生小程序</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >小程序模板、无、多文件</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >仅支持自身小程序，不存在统一性</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >仅支持自身小程序，不存在差异性</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >实现自家小程序</font></td>
		<td align="left" valign=top><font face="DejaVu Sans" >无（目标不一样）</font></td>
	</tr>
</table>


## 后期规划
- 组件库
  - “开箱即食”的组件库 c-design ，任意端用户直接安装可用
- 端扩展
  - 扩展终端框架，支付宝小程序、百度小程序、react-native
  - 基于统一规范，用户可自由扩展新的终端
  - 基于Chameleon MVVM规范转成Flutter，这部分挑战比较大，这是用静态类型dart+自带渲染引擎和框架转成机器码替代虚拟机的跨端方案；Flutter开发设计上也是基于MVVM的架构模式；我们想要做到转成dart，最基本的要在逻辑层代码支持静态类型，这也是我们努力的目标
- 流程扩展
  - 开源Chameleon后台管理平台，解决移动端页面碎片化问题，让开发者方便快速索引查看：稳定性监控、性能监控、页面预览管理（流量、标题、维护者、仓库地址）、日志统计、页面灰度上线、页面降级成H5、增量更新。
  - 开源XEditor，让非研发直接发布任意终端的简单页面，无需重复开发
- 服务扩展
  - 封装统一API服务


## FAQ

灰度几天下来收集到的FAQ：

一.各端包括小程序的接口更新频繁，如何保证框架编译的可控度和稳定性：

1. 自建输入语法标准 cml，编译输出自定的格式语法

2. 框架的runtime层实现匹配接收的编译输出代码，runtime跟随小程序更新

3. 框架整体方向一致：mvvm底层设计模式为标准设计接口

基于以上三条，你可以理解为：我们设计了一个框架的统一标准，再在各个端runtime分别实现这个框架标准，框架不变编译结果不变，因框架是自定的有足够高可控度。宏观的角度就像nodejs同时运行在window和os x系统，就像flutter运行在Android和iOS一个道理。各端小程序接口更新除非遇到不向下兼容情况，否则不影响框架，如果真遇到不向下兼容更新，这种情况下是否用框架都需要改。

二、一套代码运行多端，如何保证各个端充分的定制化空间？

基于多态协议，充分保证各端发挥，且保证最终一致性

三、各端包括小程序的接口更新后，是否一定依赖框架更新

同上一个问题，基于多态协议，可自己直接调用新的底层接口

四、用CML标准编写代码，是否增加调试成本？

我们实现了全面的语法检查功能，且在持续加强。理论上框架是提示减低调试成本，就像从原生js开发到vuejs、reactjs是否认为也增加了调试成本，见仁见智。

五、框架的多大，性能是否有影响？

1. 小程序的主要运行性能瓶颈是webview和js虚拟机（V8/javascriptCore）的传输性能，我们在这里会做优化，尽可能diff出仅修改的部分进行传输，性能会更好

2. 包大小，小程序有包大小限制，web端包大小也是工程师关心的点。首先基于多态协议，产出包纯净保留单端代码；其次框架的api和组件会按需打包。包大小是我们重点发力点，会持续优化到极致。

## 理想主义

1、我们忍受不了自己的时间浪费在重复劳动上

2、要么不做要做就到极致，一套代码运行多端本来就是理想主义，这条路很艰苦，我们却偏执的坚信一定要尽最大努力做出来，自己的努力可以为社区做出一点贡献

3、CML框架各个细节都要做到极致，我们不能容忍有设计上的缺陷，所以常常CML周会上团队成员讨论6个小时直到深夜 


### 欢迎加入官方群或关注官方公众号，与我们互动！


