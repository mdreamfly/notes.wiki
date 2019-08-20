公司上了上网行为管理系统，导致了网易音乐这些听歌软件全部跪了 -_- 但是留了一个访客wifi 只是做了流量限制 没有做访问限制
导致了小伙伴们频繁的切换wifi ... 下载工具，访问内网服务需要切回内网wifi，听歌切到访客wifi， 这操作太tmd磨人了
正好我有个外接有线的usb网卡 大致的思路就是默认流量走usb网卡路由网关，指定app走访客wifi路由网关

第一步，先通过MacOs 自带的网络管理把两张网卡的优先级做一个设置，设置未usb网卡优先级>wifi网卡
（系统偏好设置-网络-设定服务顺序...)
![](https://s2.ax1x.com/2019/08/20/mJrlYq.png)
https://s2.ax1x.com/2019/08/20/mJrlYq.png
OK，我们来看一下默认路由的策略，打开Terminal，敲netstat -nr
![](https://s2.ax1x.com/2019/08/20/mJ69w4.png)
https://s2.ax1x.com/2019/08/20/mJ69w4.png
系统自动创建了2个默认路由，看到172.16.19.1 --> usb网卡 ， 192.168.58.1 --> wifi网卡

接下来就是要解决指定app走192.168.58.1 这个路由网关
这里需要2个工具 （dispatch-proxy & Proxifier）
dispatch-proxy：解决本地启动一个代理服务器指定出口 （https://github.com/alexkirsz/dispatch-proxy）
Proxifier：解决指定app走代理服务 （https://www.proxifier.com/）

根据说明安装好2个工具后，进行相关设置：
启动 dispatch-proxy 终端输入：
> dispatch start 192.168.58.70 //192.168.58.70 是wifi网卡获取的ip地址   

这样本地默认socks5 localhost:1080 就启动了

打开Proxifier 添加proxy
[![](https://s2.ax1x.com/2019/08/20/mJRXsP.png)](https://imgchr.com/i/mJRXsP)
https://s2.ax1x.com/2019/08/20/mJRXsP.png)](https://imgchr.com/i/mJRXsP

新增rule
[![mJfikD.png](https://s2.ax1x.com/2019/08/20/mJfikD.png)](https://imgchr.com/i/mJfikD)
https://s2.ax1x.com/2019/08/20/mJfikD.png)](https://imgchr.com/i/mJfikD

然后就搞定了 打开相应APP就可以正常访问了


