Welcome to the UsingUnityCloth wiki!

准备使用cloth做纯物理计算角色衣服

### 添加方法
使用AddComponnet添加cloth组件（在运行时刻加，会由于重力掉落）
![UNITYPIC](https://github.com/ClaireJY/UsingUnityCloth/blob/master/UnityClothComp.png)

###固定cloth的方式有两种

1. 动过Edit Constraints控制
2. 添加碰撞体

###效率问题

通过控制定点数来降低CPU计算量
（待尝试）通过添加max distance为0的定点，看是否可以降低计算量

__查看定点数的方法__


