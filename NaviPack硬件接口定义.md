#　　　　　　　　**NaviPack硬件接口定义**  
##1.	版本修改信息  
|版本号|	修改日期|	修改内容|
| --------   | -----:  | :----:  |
|1.0 |	2016.07.26|	初始发布|
|1.1|	2016.08.02|	介绍接口功能|
|1.2|	2016.08.03|	修改一些表述|
|1.3|	2016.08.05|	修改了J3等接口的错误|  


##2.	接口位置　　
![](http://yqall02.baidupcs.com/file/aaa220337a5ba971889bc2bcbe0b4b85?bkt=p3-1400aaa220337a5ba971889bc2bcbe0b4b8590da6f43000000009421&fid=3290642992-250528-283883311339814&time=1470798604&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-eZlt5Z0SjsFCTuv3Nv4iCN%2Bt108%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400aaa220337a5ba971889bc2bcbe0b4b8590da6f43000000009421&sl=71630926&expires=8h&rt=pr&r=137037697&mlogid=5159599169311944373&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160810101154%281%29.png&fn=QQ%E6%88%AA%E5%9B%BE20160810101154%281%29.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5159599169311944373&dp-callid=0.1.1)
<br>
　　　　　　图１<br>
![](http://yqall02.baidupcs.com/file/24dab17ea85dffb6dcffd5dcb75eeab5?bkt=p3-140024dab17ea85dffb6dcffd5dcb75eeab58c164940000000006a0d&fid=3290642992-250528-893617569026204&time=1470798570&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-Ao95DBVKQqNI%2Bm8a82TxY%2FLtxkU%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=140024dab17ea85dffb6dcffd5dcb75eeab58c164940000000006a0d&sl=75104334&expires=8h&rt=pr&r=907787962&mlogid=5159589963821265688&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160810101207%281%29.png&fn=QQ%E6%88%AA%E5%9B%BE20160810101207%281%29.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5159589963821265688&dp-callid=0.1.1)<br>
　　　　　　　图２<br>   
![](http://yqall02.baidupcs.com/file/422b6cbf9faf9470884ea0e5a8c8e1e4?bkt=p3-1400422b6cbf9faf9470884ea0e5a8c8e1e4c2c1c885000000011a8f&fid=3290642992-250528-793008298545348&time=1470794421&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-wC0uOPK%2ByjX3Jlf8syWcy53Tv7A%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400422b6cbf9faf9470884ea0e5a8c8e1e4c2c1c885000000011a8f&sl=81264719&expires=8h&rt=pr&r=660041053&mlogid=5158476113128925151&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160810095721.png&fn=QQ%E6%88%AA%E5%9B%BE20160810095721.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5158476113128925151&dp-callid=0.1.1)<br>
　　　　　　　图3<br> 

##3.	接口定义  
###**3.1 J6 USB 主机接口**　　
![](http://obq6hohmw.bkt.clouddn.com/5.png) <br> 

|PIN|	信号名|	描述|	类型/方向|	电压|  
| --------   | :-----:  | :----:  |:----:  | :----:  |   
|1|	VBUS|	   USB 电源	 |  电源|	5V|  
|2|	USB_HOST_DM	|USB2.0	|信号|	|  
|3|	USB_HOST_DP	|USB2.0	|信号|	|  
|4|	GND	|地|	地|	0|  
|5|	GND	|屏蔽地|	地|	0|  
**备注：可接入WIFI模块，也可接入USB串口。如果想要navipack通过无线网络与客户端通信，可以在这里接入WIFI模块。如果底盘控制器的数据输出是USB串口方式，可接入此处，实现与navipack通信。**


###**3.2  J1 HDMI 接口**
 　　　　　　　　　　![](http://yqall02.baidupcs.com/file/1e421d7c0d694bb24c89e5afa5512741?bkt=p3-14001e421d7c0d694bb24c89e5afa5512741ca1778ce0000000075f9&fid=3290642992-250528-764022067783940&time=1470793549&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-te3s%2B%2B9eUc4JC%2FmTre2KciEcBn0%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=14001e421d7c0d694bb24c89e5afa5512741ca1778ce0000000075f9&sl=77201487&expires=8h&rt=pr&r=760480136&mlogid=5158242150465760429&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808200811.png&fn=QQ%E6%88%AA%E5%9B%BE20160808200811.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5158242150465760429&dp-callid=0.1.1)　　


备注：提供了调试可视化接口，正常情况下不使用。
<br>

###**3.3 J13 USB 从机接口**
 ![](http://yqall02.baidupcs.com/file/0f69886f84b978adaddfff70b5bf92ed?bkt=p3-14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&fid=3290642992-250528-623629122445929&time=1470793616&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-38uG4OK2yUvGe6nWoVrtbShgM%2Fk%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&sl=77201487&expires=8h&rt=pr&r=606039561&mlogid=5158260060682601496&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808201029.png&fn=QQ%E6%88%AA%E5%9B%BE20160808201029.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5158260060682601496&dp-callid=0.1.1)  
 
|PIN|	信号名|	描述|	类型/方向|	电压| 
| --------   | :----:| :----:  |:----:  |:----:  |
|1	|VBUS|	   USB 电源|	   电源|	5V|  
|2|	USB_OTG_DM|	USB2.0|	信号|  	
|3|	USB_OTG_DP|	USB2.0|	信号|  	
|4|	GND|	地|	地|	0|  
备注：该接口实现navipack算法板与客户端（上位机）通信（USB串口）。


###**3.4  oJ3 UART 通讯接口**  
![](http://yqall02.baidupcs.com/file/0f69886f84b978adaddfff70b5bf92ed?bkt=p3-14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&fid=3290642992-250528-623629122445929&time=1470793616&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-38uG4OK2yUvGe6nWoVrtbShgM%2Fk%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&sl=77201487&expires=8h&rt=pr&r=606039561&mlogid=5158260060682601496&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808201029.png&fn=QQ%E6%88%AA%E5%9B%BE20160808201029.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5158260060682601496&dp-callid=0.1.1)  

|PIN|	信号名|	描述|	类型/方向|	电压|  
| --------   | :----: | :----:  | :----:  |:----:  | 
|1|	UART_RX|	UART接收|	输入	  |  3.3V|  
|2	|UART_TX	|UART发送|	输出|	3.3V|  
|3	| GND|	   地|	地	|  0|  
|4	| VCC|	输入电源|	电源|	5V/0.80A，带算法板，如图1；|  

备注：算法板（图1）上的oJ3接口实现算法板与底盘控制器通信（串口），也是我们模组最主要的接口，附件的通讯协议和示例代码也是针对此接口的；算法板的工作流程可以参考附件《navipack工作流程及常见问题解答》。


###**3.5 J3 UART 通讯接口**  
 ![](http://yqall02.baidupcs.com/file/0f69886f84b978adaddfff70b5bf92ed?bkt=p3-14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&fid=3290642992-250528-623629122445929&time=1470793616&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-38uG4OK2yUvGe6nWoVrtbShgM%2Fk%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=14000f69886f84b978adaddfff70b5bf92edd201a552000000003737&sl=77201487&expires=8h&rt=pr&r=606039561&mlogid=5158260060682601496&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808201029.png&fn=QQ%E6%88%AA%E5%9B%BE20160808201029.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5158260060682601496&dp-callid=0.1.1) 
 
|PIN|	信号名|	描述|	类型/方向|	电压|  
| --------   | :----: | :----:  | :----:  |:----:  | 
|1|	UART_TX	UART发送|	输出|	    3.3V|   
|2	|UART_RX	UART接收|	输入|	3.3V|  
|3|	 GND|	地|	地|	  0|  
|4|	 VCC|	输入电源|	电源|	5V/0.35A ，不带算法板，如图2；|  
  备注：如要单独看激光雷达扫描的2维点云图，将激光雷达板(图2）上的J3口与电脑通过CP2102 串口模块连接即可；

**注意：J3与oJ3通信输入输出接口位置不同。**