## 常见相机使用
1. 普通相机（Camera）
已废弃，由透视相机或正交相机代替。

2. 透视相机（PerspectiveCamera）
透视相机是类人眼的相机，即遵循透视图的效果，近小远大。

![透视相机](https://dn-mhke0kuv.qbox.me/98ff6841fd801e38571a.jpeg)

参数：fov, aspect, near, far
- fov：垂直方向上的可视范围，类似人眼上下能看到的角度
- aspect：相机的宽高比，一般是视图的宽高比
- near：可视的最近距离
- far：可视的最远距离

```
var camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
```

3. 正交相机（OrthographicCamera)）
正交视图类似平行光照过去

![正交相机](https://dn-mhke0kuv.qbox.me/8d2fade1188db148461e.jpg)

参数：left, right, top, bottom, near, far
- left：左侧能看到的范围
- right:右侧能看到的范围
- top:上侧能看到的范围
- bottom:下侧能看到的范围
- near:可视的最近距离
- far:可视的最远距离

```
var camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 1, 10);
```
## 附录：
相机也是一个场景中的3DObject，所以也拥有其他3DObject的方法，另外相机支持朝向某点（lookAt）