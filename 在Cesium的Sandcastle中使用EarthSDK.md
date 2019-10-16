# 在Cesium的Sandcastle中使用EarthSDK

## 代码

```
function earthStartUp() {
    var earth = new XE.Earth('cesiumContainer');
    earth.sceneTree.root = {
        "children": [
            {
                "czmObject": {
                    "name": "默认离线影像",
                    "xbsjType": "Imagery",
                    "xbsjImageryProvider": {
                        "createTileMapServiceImageryProvider": {
                            "url": XE.HTML.cesiumDir + 'Assets/Textures/NaturalEarthII',
                            "fileExtension": 'jpg',
                        },
                        "type": "createTileMapServiceImageryProvider"
                    }
                }
            },
        ]
    };
}

window.Cesium = Cesium;
window.xbsjEarthDir = 'http://127.0.0.1:81/XbsjEarth/';
require(['http://127.0.0.1:81/XbsjEarth/XbsjEarth.js'], function () {
    XE.ready().then(earthStartUp);
});
```

![image](https://user-images.githubusercontent.com/13550568/66894017-febe9280-f021-11e9-8f24-4b2de9ac8fd1.png)