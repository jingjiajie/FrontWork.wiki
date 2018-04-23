&emsp;&emsp;**分页视图**(**PagerView**)是FrontWork提供的一款用于查询数据分页的视图。它作为视图，为用户显示当前页码，以及提供前后翻页等功能。和搜索视图一样，分页视图也是不能够独立工作的。它需要适配器去适配到同步器，才能完成完整的分页查询功能。下面让我们来认识一下分页视图：

![分页视图控件](./images/pagerView_component.png)

&emsp;&emsp;将分页视图拖放到窗口中，就可以看到上图的效果。让我们看一下分页视图有哪些属性：
![分页控件属性](./images/pagerView_properties.png)  
&emsp;&emsp;可以看到，分页控件只有一个属性：PageSize，用来设定每页的大小，即每页显示多少条数据。另外，分页控件还有两个属性，不在设计器上显示，而是可以用代码获取或设置。
```cs
//当前页码，从1开始，不可大于TotalPage
public long CurrentPage; 

//总页码数，从1开始。不可小于CurrentPage
public long TotalPage;
```

&emsp;&emsp;我们后面即将介绍的分页视图相关的适配器就是利用这些属性对分页控件和同步器进行适配的。

[将分页视图和搜索视图与JsonREST同步器进行连接 - SearchPagerJsonRESTAdapter](适配器%20-%20搜索视图分页视图-JsonREST适配器)