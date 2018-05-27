# 选项卡视图
&emsp;&emsp;**选项卡视图**(**TabView**)是FrontWork提供的一款可以为用户显示选项卡的视图。选项卡是Windows上最常见的组件之一了，想必读者一定认识选项卡
<center>

![选项卡](./images/tabView_on_windows.png)
图为Windows任务管理器中的选项卡  
</center>

&emsp;&emsp;使用**TabView**，我们可以将选项卡与FrontWork的组件相连接，极为方便地为用户提供选项卡界面。下面让我们认识一下FrontWork中的TabView  
![TabView预览图](./images/tabView_properties.png)
(为了体现TabView的轮廓，我们将窗口背景设置为了蓝色)

## TabView的属性
> **ModelBox**：绑定的ModelBox  
>说明：TabView会根据所绑定的ModelBox中的Model来自动调整各个Tab。对于每一个ModelBox中的Model，会显示一个Tab。ModelBox中的当前Model对应TabView的选中Tab，同时当用户选中了另一个Tab的时候，ModelBox的当前Model也会同步变化为用户的选中项。