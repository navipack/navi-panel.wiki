#　　　　　**雷达串口调试工具**
#　　　　　　　**使用说明**
<br>
　　　　　　　　　　　　　　姓名：周江涛  
　　　　　　　　　　　　　　2016.08.04
##**1	快速上手**  
雷达调试工具模拟上位机给下位机收发数据，如下图：  
![](http://yqall02.baidupcs.com/file/ec7a914e5a59ef61c6c462f413fd5849?bkt=p3-1400ec7a914e5a59ef61c6c462f413fd58498ff8e93500000000b9ef&fid=3290642992-250528-600857930235771&time=1470835006&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-wDZs%2BNZkCSa6LNxexWtFuOumwUg%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400ec7a914e5a59ef61c6c462f413fd58498ff8e93500000000b9ef&sl=78970958&expires=8h&rt=pr&r=848600483&mlogid=5169370650648260013&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809092149.png&fn=QQ%E6%88%AA%E5%9B%BE20160809092149.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169370650648260013&dp-callid=0.1.1)


###**1.1	下发线速度和角速度：**  
首先需要打开串口，在串口编辑框里输入串口号，点击打开，如果打开失败，请在设备管理器里检查串口号是否正确，打开成功后，后面才可以收发数据(如角速度，线速度)，线速度和角速度可以同时发，未填写的项，不会被发送下去。  
###**1.2	下发自定义数据（可以收发所有数据，适用于特别熟悉协议的客户）：**  
1)	选择设备地址，(只有算法控制器和底盘控制器两个地址)  
2)	选择功能码，每个功能码对应了一个结构体，一个结构体中有多个成员，因此，一个功能码可以代表多项功能。  
3)	偏移量指定了从哪个结构体成员开始，长度则是从偏移位置开始算起，有多少个字节长。  


下面举一个例子：  
Typedefstruct S  
{  
　Char a;  
　Char b;  
　Int c;  
　Int d;//线速度  
　Int f;  
}S;  
　　假设成员d为线速度，如果仅需要下发线速度，那么发送成员d即可，偏移量为6，长度为4字节。偏移量的计算是指它在结构体中(内存中)偏移了多少个字节。  
　　偏移量指定了从哪个结构体成员开始，长度则是从偏移位置开始算起，有多少个字节长  
4) 数据内容窗口如何填充？    
　　如果需要发送一个int值为256的，则应该填写00 00 01 00(小端)，发送长度为4。    
5）再举一个实战例子，现在我要发送角速度，如何根据《NaviPack通讯协议.docx》文档，填写窗口需要的值？  
　　打开协议文档《NaviPack通讯协议.docx》，查找“角速度”，可以看到一共有五处提到此名字：  
 ![](http://yqall02.baidupcs.com/file/8f88e7946da6b5bcc912a5d90af63b3f?bkt=p3-14008f88e7946da6b5bcc912a5d90af63b3ffa8d888b00000000f35e&fid=3290642992-250528-1078222324037234&time=1470835089&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-DwtzzN%2B3lvMSEAw%2FfY902IaJ%2BUI%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=14008f88e7946da6b5bcc912a5d90af63b3ffa8d888b00000000f35e&sl=78970958&expires=8h&rt=pr&r=518695177&mlogid=5169392982139279835&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809092926.png&fn=QQ%E6%88%AA%E5%9B%BE20160809092926.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169392982139279835&dp-callid=0.1.1)
<br>
　　其中，状态寄存器，用来供上位机读取，控制寄存器，用来供上位机写入。  
**注意：**同样是读状态控制器，底盘和算法使用的结构体是不同的。  
　　现在我们要来读取算法控制器的线速度：根据文档内容如下：  
 ![](http://yqall02.baidupcs.com/file/40c28c66d1038d8e1cc167c037e453ce?bkt=p3-140040c28c66d1038d8e1cc167c037e453cea587d93200000000c411&fid=3290642992-250528-693405183947&time=1470835474&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-59ZY%2FSy5wKD25qOzyMW%2Ftd44Xgc%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=140040c28c66d1038d8e1cc167c037e453cea587d93200000000c411&sl=77856846&expires=8h&rt=pr&r=788404492&mlogid=5169496182701311061&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809093044.png&fn=QQ%E6%88%AA%E5%9B%BE20160809093044.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169496182701311061&dp-callid=0.1.1)<br>
 　![](http://yqall02.baidupcs.com/file/d6be46c20a74d171bcec6628e100ef11?bkt=p3-1400d6be46c20a74d171bcec6628e100ef112e712f60000000002b63&fid=3290642992-250528-437385990483892&time=1470835173&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-i5m3zayDcRUMKfOj8vgIni1aDE8%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400d6be46c20a74d171bcec6628e100ef112e712f60000000002b63&sl=78970958&expires=8h&rt=pr&r=559331961&mlogid=5169415174239286048&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809093329.png&fn=QQ%E6%88%AA%E5%9B%BE20160809093329.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169415174239286048&dp-callid=0.1.1)
 <br>
　　可以看到线速度是第二个成员，类型为int32，而第一个成员是8位宽，因此偏移量是1Byte，如果要发送值为17，那么在调试工具界面的自定数据上，做如下选择与填充：  
 ![](http://yqall02.baidupcs.com/file/ffac5cb28ec26902be9d5c4fe97ed955?bkt=p3-1400ffac5cb28ec26902be9d5c4fe97ed955983b02e400000000123e&fid=3290642992-250528-35637586856587&time=1470835234&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-Oobdsnn7S7LU1%2FnXAPY%2BFkfJdLw%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400ffac5cb28ec26902be9d5c4fe97ed955983b02e400000000123e&sl=77856846&expires=8h&rt=pr&r=263890447&mlogid=5169431903707218098&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809093505.png&fn=QQ%E6%88%AA%E5%9B%BE20160809093505.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169431903707218098&dp-callid=0.1.1)<br>
　　在您做出选择后，左边的日志窗口会打印出您的操作。如下：  
 ![](http://yqall02.baidupcs.com/file/226ae357e29793eb35d42e6f144c45d9?bkt=p3-1400226ae357e29793eb35d42e6f144c45d9b1e6b2650000000039ec&fid=3290642992-250528-728573831889440&time=1470835242&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-E%2Bs6u7zTo3E2m7aKx8zFNS%2BTNfQ%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=1&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400226ae357e29793eb35d42e6f144c45d9b1e6b2650000000039ec&sl=77856846&expires=8h&rt=pr&r=519205321&mlogid=5169434105115420492&vuk=3290642992&vbdid=1099316943&fin=QQ%E6%88%AA%E5%9B%BE20160809093702.png&fn=QQ%E6%88%AA%E5%9B%BE20160809093702.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5169434105115420492&dp-callid=0.1.1)
<br>
　　如果您收到了数据，则会在窗口左边打印出收到数据的二进制形式，和结构体形式。