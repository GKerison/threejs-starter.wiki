## 1. Mesh的变化操作

- 移动 (position)

```
//左移1个单位
mesh.position.x = -1;
//上移1个单位
mesh.position.y = 1;
```

- 缩放 (scale)
```
//X方向缩小一半，Y方向不变，Z方向放大2倍
mesh.scale.set(0.5,1,2);
```
- 旋转
```
//绕Y轴旋转45度
mesh.rotation.y = Math.PI / 4;
//绕X轴旋转45度
mesh.rotation.x = THREE.Math.degToRad(45);
```
## 2. 附录角度弧度示意图
![角度弧度示意图](http://davidscottlyons.com/threejs/presentations/frontporch14/images/unit-circle-radians.png)

## 3. 附录类时钟旋转
```
/**
 * 圆形变化（类时钟）
 */
var x = 0;
var step = 2 * Math.PI / 360;
function updateClock(mesh) {
    mesh.position.x = Math.cos(x);
    mesh.position.y = Math.sin(x);
    x = (x + step) % (2 * Math.PI);
}
```