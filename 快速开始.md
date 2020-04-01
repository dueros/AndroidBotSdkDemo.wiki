## 前言
本文档介绍了Android App接入小度设备操作流程，开发者可以按照如下步骤，完成Android App接入小度设备。
## 一. 技能创建
### 1.1 登录技能开放平台，申请开发者认证（若已认证，此步骤可跳过）
[技能开放平台地址](https://dueros.baidu.com/dbp),点击**开发者认证**开始认证流程。开发者认证需要2个工作日完成审核。
![开发者认证入口](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/require-auth.png)

### 1.2 激活AndroidApp技能开发权限（若已激活，此步骤可跳过）
AndroidApp类型技能尚处于内测阶段，需要进入到如下页面，激活AndroidApp技能开发权限。[激活地址](https://dueros.baidu.com/dbp/bot/index#/authorization)

**激活码**:  *8ea5dfe6-2b25-83d8-0f0b-8285ab6a7869-19c45ea4-6deb-a02d-fd36-410c8bb75e86*

### 1.3 AndroidApp技能创建
#### 1.3.1 进入 [控制台](https://dueros.baidu.com/dbp/main/console) 
#### 1.3.2 点击创建新技能，开始技能创建。
本例中，我们创建了一个测试技能，包名：*com.test.northeast* （包名仅做演示，各位注意此包名传递流程即可。为避免包名冲突导致技能创建失败，请开发者自行定义包名）

![创建技能入口](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/create-skill.png)
#### 1.3.3 点击 自定义 -> Android App，然后拖到底部就看到技能信息填写页面了
![选择AndroidApp类型](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/select-Android-app.png)
![AndroidApp技能创建](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/create-Android-skill.png)


### 1.4 技能创建完毕，可以看到技能信息如图

![技能信息](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/skill-info.png)
### 1.5 开启调试技能模式

![开启调试技能模式](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/open-dbp-debug.png)

## 二. 运行测试工程
### 2.1 Clone当前代码库，并导入AndroidStudio。
```bash
git clone https://github.com/dueros/AndroidBotSdkDemo.git
```
### 2.2 替换包名为我们刚刚创建技能的包名：*com.test.northeast*
![修改包名](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/change-pkg-name.png)
### 2.3 替换我们刚刚创建的技能id + signatureKey
![替换id+key](https://github.com/dueros/AndroidBotSdkDemo/blob/master/doc/resources/wiki-resource/quick-start/change-botid-signkey.png)
### 2.4 安装测试工程到小度设备[安装常见问题](https://github.com/dueros/AndroidBotSdkDemo/blob/master/FAQ.md)

## 三. 在小度设备上调起应用
### 3.1 调起之前的checklist
* 确认小度设备登录的百度账号 和 技能开发者的百度账号为同一个账号（BDP登录账号参考[章节1.1](https://github.com/dueros/AndroidBotSdkDemo/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B#11-%E7%99%BB%E5%BD%95%E6%8A%80%E8%83%BD%E5%BC%80%E6%94%BE%E5%B9%B3%E5%8F%B0%E7%94%B3%E8%AF%B7%E5%BC%80%E5%8F%91%E8%80%85%E8%AE%A4%E8%AF%81%E8%8B%A5%E5%B7%B2%E8%AE%A4%E8%AF%81%E6%AD%A4%E6%AD%A5%E9%AA%A4%E5%8F%AF%E8%B7%B3%E8%BF%87)）
* 确认待调试的技能已经开启调试模式 （参考[章节1.5](https://github.com/dueros/AndroidBotSdkDemo/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B#15-%E5%BC%80%E5%90%AF%E8%B0%83%E8%AF%95%E6%8A%80%E8%83%BD%E6%A8%A1%E5%BC%8F)）
* 在小度设备上，语音说"**小度小度，打开调试技能模式**"
* 在小度设备上，语音说"小度小度，打开测试东北"

至此，应用成功调起。

## 四. 全流程回顾
1. 创建技能
2. 在技能平台开启调试技能模式
3. 下载并导入测试工程
4. 修改代码，替换botId,packageName,signatureKey。打包生成测试应用，并安装到测试的小度设备上
5. 小度设备上打开调试技能模式
6. 调起应用