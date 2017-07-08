## 1. 相机的轨迹控制辅助

OrbitControls用来辅助控制相机的移动、缩放、旋转。

- 引入轨迹控制器
```
 <script src="../libs/js/controls/OrbitControls.js"></script>
```

- 创建控制器
```
var controls = new THREE.OrbitControls( camera );
```

- 配置控制器
```
controls.enablePan
controls.enableZoom
controls.enableRotate
controls.minDistance
controls.maxDistance
controls.minPolarAngle
controls.maxPolarAngle
```

- 更新控制器
```
controls.update();
```