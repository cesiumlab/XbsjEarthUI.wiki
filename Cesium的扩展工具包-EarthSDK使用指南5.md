# Cesium的扩展工具包-EarthSDK使用指南5

## 前言

这里详述EarthSDK的内部结构并汇总相关资源。

#### EarthSDK内部结构图解

EarthSDK内部包含了Cesium、XbsjCesium（Cesium插件库）和XbsjEarth（响应式属性库）三个部分，他们三者的关系如图所示：

![EarthSDK结构图](https://upload-images.jianshu.io/upload_images/80648-441d70fdcde180a1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

XbsjEarthUI则是建立在EarthSDK基础上的一套UI库，用户可以根据需要选择使用。

![XbsjEarthUI](https://upload-images.jianshu.io/upload_images/80648-7b4e217bc60dd7a4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### EarthSDK内部结构说明

EarthSDK下载下来以后，会发现它主要有四个目录组成。如图所示：  
![Earth文件资源说明](https://upload-images.jianshu.io/upload_images/80648-8fb76120259fe11b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

```
EarthSDK 目录结构树
├─Apps
│  ├─assets  // 部分样例资源
│  ├─Demos // 存放一些案例
│  │  └─Viewer // XbsjEarthUI编译出来的视景器
│  ├─Examples // 存放大量EarthSDK构建的使用示例
├─XbsjCesium // Cesium和XbsjCesium插件的js库
│  ├─Assets
│  ├─ThirdParty
│  ├─Widgets
│  ├─Workers
│  └─XbsjTools
├─XbsjEarth // XbsjEarth的js库
│  ├─Documentation
│  ├─images
│  └─thirdParty
└─XbsjEarthUI // XbsjEearthUI编译出来以后的js库
    ├─assets
    └─Documentation
```
如果需要以此定制三维应用程序时，只有XbsjCesium和XbsjEarth是必选的。

![建立自己的三维应用程序时](https://upload-images.jianshu.io/upload_images/80648-63698011b802d43b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## EarthSDK的资源汇总

* 使用指南
    * github https://github.com/cesiumlab/XbsjEarthUI/wiki  
    * 知乎 https://zhuanlan.zhihu.com/p/80749244  

* 视景器 https://earthsdk.com/v/last/Apps/Demos/Viewer/index.html  
* 示例集 https://earthsdk.com/v/last/Apps/Examples/  

* API文档
    * EearthSDK API文档 https://earthsdk.com/v/last/XbsjEarth/Documentation/  
    * Cesium API文档：http://earthsdk.com/c/1.60/Build/Documentation/index.html  
    * XbsjEarthUI API文档 https://earthsdk.com/v/last/XbsjEarthUI/Documentation/  

* EarthSDK & XbsjEarthUI 源码地址  
    * github: https://github.com/cesiumlab/XbsjEarthUI
    * gitee(国内服务器，速度较快): https://gitee.com/cesiumlab/XbsjEarthUI

* EarthSDK & XbsjEarthUI 近期发布的版本
    * EarthSDK+XbsjEarthUI(最新版，可能不稳定)： https://earthsdk.com/v/last/ (下载)[https://earthsdk.com/v/last.zip]
    * EarthSDK+XbsjEarthUI 1.1.0(2019/9/2): https://earthsdk.com/v/v1.1.0 (下载)[https://earthsdk.com/v/v1.1.0.zip]
    * EarthSDK+XbsjEarthUI 1.0.1(2019/8/1): http://earthsdk.com/v/v1.0.1 (下载)[http://earthsdk.com/v/v1.0.1.zip]

---

欢迎关注 **Cesium实验室** ，QQ群号：[830157717](https://jq.qq.com/?_wv=1027&k=5a6szYW)。

![QQ群](https://upload-images.jianshu.io/upload_images/80648-a272e72e3199538f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


