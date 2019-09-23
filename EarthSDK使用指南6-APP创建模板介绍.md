# EarthSDK使用指南6-APP创建模板介绍

## 前言

为了方便大家使用EarthSDK来创建三维APP，提供了一些方便使用的模板。

## 模板结合

### EarthSDK-simple-App

地址：https://github.com/cesiumlab/EarthSDK-simple-App  

这是一个最简单的模板，没有使用任何第三方库（例如webpack），主要目的是为了方便理解构建APP的过程。  
可以使用npm全局安装http-server，来在本地查看该网页。  
或者使用其他http服务器查看也是可以的。  

### EarthSDK-webpack-App

地址：https://github.com/cesiumlab/EarthSDK-webpack-App  

这是一个基于webpack和npm创建的APP。通过webapck打包可以将文件进行压缩混淆，减少js文件的大小和加载时间，从而带来更好的浏览体验。
EarthSDK是通过npm install earthsdk的方式引入的，方便引入最新的EarthSDK。

调试时，需要执行 ```npm run dev```
打包时，需要执行 ```npm run build```

如果开发者，希望自行引入EarthSDK文件，也可以通过在根目录下建立Static目录，然后将EarthSDK文件放在此目录下来使用。  
不过需要注意的是：此时调试执行 ```npm run dev2``` ; 打包执行 ```npm run build2``` 。  






