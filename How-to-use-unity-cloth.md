

### 添加方法
使用AddComponnet添加cloth组件（在运行时刻加，会由于重力掉落）\
![UNITYPIC](https://github.com/ClaireJY/UsingUnityCloth/blob/master/UnityClothComp.png)

### 设置相关效果

1. 动过Edit Constraints控制，值越大的地方摆动越明显\
![UNITYPIC](https://github.com/ClaireJY/UsingUnityCloth/blob/master/Constraints.png)\
值小的地方，定点的位置越是固定，也就是不会收物理影响

2. 添加碰撞体
主要目的是防止穿插，可以在关键的骨骼上添加碰撞，然后关联到cloth上面

### 效率问题

尝试通过控制定点数来降低CPU计算量，但是优化效率并不明显


这是一个很详细的讲cloth的链接 https://www.polygon-treehouse.com/blog/2017/8/4/howtoponcho
