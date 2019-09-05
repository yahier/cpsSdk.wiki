## 使用步骤
1.添加京东cps的引用 参考https://union.jd.com/manager/appMng(需要登录)
   如果不需要app直接跳转京东app(这个过程可以在demo中打开商品列表，打开京东的商品点击自买省体验 手机需要安装京东app),可以不用去京东注册，直接引用demo中的京东cps项目(名称是812d2a20aa5eee77bb7972c9daa28c4a).
    在京东cps上注册app的相关截图如下:

2.添加第三方组件的引用.            参考demo中build.gradle

3.设置初始化数据和下拉样式.     参考demo中的MyApplication
   其中初始化数据包括皇瑞数据【appKey,appSecret,和自定义参数，商品列表参数，订   单列表参数】，微信的appId,京东数据【京东appKey ,京东appSecret】详细注释请查看demo中MyApplication类的initCpsData方法

4.实现页面跳转.                           参考demoTestActivity



## 注意事项
1.minSdkVersion是19  参考demo config.gradle文件

2.由于sdk中使用了java8的lambda表达式，所以需要在构建文件中申明     javaVersion1.8.  参考app模块的build.gradle文件

3.无论是否在京东注册app,都必须要引用京东的cps模块 京东appKey,appSecret传参是可选的。

4.sdk中使用了glide okhttp3 微信，代码混淆可以参考demo中 proguard-rules.pro文件