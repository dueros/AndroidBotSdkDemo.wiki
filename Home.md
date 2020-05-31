## 1. 导读
本Wiki介绍了，如何在小度在家有屏音箱设备上，接入Apk类型技能。主要包含如下内容：
1. **_快速开始 APK接入小度设备 (L1)_** 介绍了技能创建，demo安装和调起，快手上手Apk类型技能接入小度设备。
2. **_语音交互之 本地自定义语音交互模型（L2)_** 介绍了如何快速引入语音交互能力，为用户带来全新交互体验。
3. **_语音交互之 云端配置语音交互模型（L3)_** 介绍了如何通过配置云端语音交互模型，优化语音交互体验。
4. **_附1 . DuerShow特色能力 手势控制_** 介绍如何通过引入小度设备手势控制能力，让用户体验打个手势就能操控设备的黑科技。

## 2. 应用分级
DuerOS内部，面向用户体验的一套技能分类标准。DuerOS技能分为L1~L4等级。更高的应用等级，代表更好的用户体验，更加深入的合作。同样，更好的用户体验，会带来更多的资源，流量，收益。
![技能分级](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/DuerOS%E6%8A%80%E8%83%BD%E5%88%86%E7%BA%A7.png)
## 3. 本地自定义语音交互 VS 云端配置语音交互
在文档列表中，语音交互模型创建方式我们分为两种：
1. 本地自定义语音交互模型
2. 云端配置语音交互模型

以上两种方式都可以完成语音交互，两个方式的特点和适用场景如下表格：
<table style="border-collapse: collapse; min-width: 100%;">
    <colgroup>
        <col style="width: 130px;" />
        <col style="width: 129px;" />
        <col style="width: 77px;" />
        <col style="width: 294px;" />
        <col style="width: 264px;" /></colgroup>
    <tbody>
        <tr>
            <td style="background-color: rgb(234, 234, 234); border: 1px solid rgb(187, 187, 187); width: 130px; padding: 8px;">
                <div>交互类型</div></td>
            <td style="background-color: rgb(234, 234, 234); border: 1px solid rgb(187, 187, 187); width: 129px; padding: 8px;">
                <div>实现方案</div></td>
            <td style="background-color: rgb(234, 234, 234); border: 1px solid rgb(187, 187, 187); width: 77px; padding: 8px;">
                <div>优点</div>
                </td>
            <td style="background-color: rgb(234, 234, 234); border: 1px solid rgb(187, 187, 187); width: 294px; padding: 8px;">缺点</td>
            <td style="background-color: rgb(234, 234, 234); border: 1px solid rgb(187, 187, 187); width: 264px; padding: 8px;">
                <div>示例</div></td>
        </tr>
        <tr>
            <td>
                本地自定义</td>
            <td>
                在代码中写死交互模型
            </td>
            <td>实现简单，可以根据逻辑动态设置</td>
            <td>
                后续升级更新需要发版</td>
            <td>
                滑动列表，只支持当前屏幕内的交互组件
             </td>
        </tr>
        <tr>
            <td>
                云端配置</td>
            <td>
                在DBP平台完成交互模型配置
            </td>
            <td>
               <div>1. 维护简单，不依赖App发版</div>
               <div>2. 功能丰富，支持自定义词典，槽位</div>
               <div>3. 与DuerOS深度融合，交互体验更好</div>
            </td>
            <td>
                <div>1. Application作用域，无法根据页面动态切换</div>
                <div>2. 无法根据业务逻辑动态配置</div></td>
            <td>
                复杂语音交互场景，查询某地天气等等
             </td>
        </tr>
 
   </tbody>
</table>