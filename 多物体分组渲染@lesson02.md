## 1. 多物体分组渲染

- 创建分组并添加到场景中
```
var group = new THREE.Group();
scene.add(group);
```

- 创建物体并添加到分组中
```
/**
 * 创建一个Box
 */
function createBox(size) {
    var geometry = new THREE.BoxGeometry(size, size, size);
    var material = new THREE.MeshNormalMaterial();
    var box = new THREE.Mesh(geometry, material);
    return box;
}

for (var i = 1; i <= 3; i++) {
    var box = createBox(i);
    box.position.x += 10 * (i - 2);
    box.position.y += 10 * (i - 2);
    group.add(box)
}
```

- 更新分组信息
```
function updateFrame(group) {
    group && group.children && group
        .children
        .forEach(function (box) {
            box.rotation.x += 0.01;
            box.rotation.y += 0.01;
        }, this);
}
```

- 分组的一些常用操作
```
console.log(group.children); // [boxs]
console.log(group.parent); // scene
var box1 = group.children[0]; //获取分组中的某个物体
console.log(box1);
// box1.visible = false; group.remove(box1) //移除
```

----
尽量简化，前面介绍过的东东一般不说明了。