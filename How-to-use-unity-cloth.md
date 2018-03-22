

### 添加方法
使用AddComponnet添加cloth组件（在运行时刻加，会由于重力掉落）
![UNITYPIC](https://github.com/ClaireJY/UsingUnityCloth/blob/master/UnityClothComp.png)

### 固定cloth的方式有两种

1. 动过Edit Constraints控制
![UNITYPIC](https://github.com/ClaireJY/UsingUnityCloth/blob/master/Constraints.png)
值小的地方，定点的位置越是固定，也就是不会收物理影响
2. 添加碰撞体

### 效率问题

尝试通过控制定点数来降低CPU计算量，但是优化效率并不明显



