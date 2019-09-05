## 使用步骤
#### 1.添加京东cps的引用 参考https://union.jd.com/manager/appMng(需要登录)
   如果不需要app直接跳转京东app(这个过程可以在demo中打开商品列表，打开京东的商品点击自买省体验 手机需要安装京东app),可以不用去京东注册，直接引用demo中的京东cps项目(名称是812d2a20aa5eee77bb7972c9daa28c4a).
    在京东cps上注册app的相关截图如下:
     ![](https://note.youdao.com/yws/public/resource/37c9098c47ccba74a32fa62d9b1ef146/xmlnote/8E6BBAB538764B2CA8964E3A5384F66F/70568)
  
![](https://note.youdao.com/yws/public/resource/37c9098c47ccba74a32fa62d9b1ef146/xmlnote/8B85FD5AAC1C455BA42546C25FA88A69/70570)

#### 2.添加第三方组件的引用.            参考demo中build.gradle

#### 3.设置初始化数据和下拉样式.     参考demo中的MyApplication
  其中初始化数据包括皇瑞数据【appKey,appSecret,和自定义参数，商品列表参数，订   单列表参数】，微信的appId,京东数据【京东appKey ,京东appSecret】详细注释请查看demo中MyApplication类的initCpsData方法

      //【必传】初始化皇瑞cps数据,参数分别是isDebug,app在皇瑞平台的appKey,appSecret和自定义参数
      CpsDataInit.init(true, "5E55FB38", "F43C77255E55FB385608A2341D1F4FEE", "hrsdk-android");

      //【必传】初始化微信数据 第二个参数是app的wxAppId 若不传此数据。商品详情页面不能分享
      CpsDataInit.initWxData(getContext(), "wx20bab5a1c1c013af");

      //【可选】初始化京东cps数据，实现直接跳转京东app功能 如果没有在京东上注册app,可以不用初始化此项
      CpsDataInit.initJDCps(this, "5309751011132626902807a6bea79d70", "d8385c94ab534200b63a96d6375fe66d", new CpsDataInit.OnJDcpsInitListener() {
          @Override
          public void onResult(boolean b, String s) {
              Log.e("京东初始化", b + " " + s);
          }
       });

        //【可选】初始化商品列表页面样式 第一个参数是需要展现的供应商栏目 0表示全部 1表示拼多多 2表示京东。第二个参数是按钮的文案 请查看demo 商品列表页面
        CpsDataInit.setGoodsListParams(Arrays.asList(0, 1, 2), "我要买");

        //【可选】初始化订单列表页面样式，第一个参数表示是否显示按钮，第二个按钮表示按钮文案 请查看demo订单列表页面
        CpsDataInit.setOrderListParams(true, null);

#### 4.实现页面跳转.                           参考demoTestActivity  
  跳转到商品列表页面  
  Intent intentGoods = new Intent(this, CpsGoodsListAct.class);   
  intentGoods.putExtra("nickName", "bingo");//用户昵称示例  
  startActivity(intentGoods);

  跳转到订单页面  
  Intent intentOrderList = new Intent(this, CpsOrderListAct.class);  
   startActivity(intentOrderList);  

   跳转到账单列表页面  
   Intent intentBillList = new Intent(this, CpsBillListAct.class);  
   startActivity(intentBillList);  

   跳转到账户主页  
   Intent intentWithDraw = new Intent(this, CpsWithdrawMainAct.class);  
   intentWithDraw.putExtra("nickName", "bingo");  //用户昵称示例 
   startActivity(intentWithDraw);


-------

## 注意事项
1.minSdkVersion是19  参考demo config.gradle文件

2.由于sdk中使用了java8的lambda表达式，所以需要在构建文件中申明     javaVersion1.8.  参考app模块的build.gradle文件

3.无论是否在京东注册app,都必须要引用京东的cps模块 京东appKey,appSecret传参是可选的。

4.sdk中使用了glide okhttp3 微信，代码混淆可以参考demo中 proguard-rules.pro文件  

5.使用到的Activity文件，需要在manifest文件中注册。
