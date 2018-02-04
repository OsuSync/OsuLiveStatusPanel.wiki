## 简介
---
本插件依赖于`NowPlaying`(以下简称NP或者`OsuRTDataProvider`(以下简称ORTDP),用户可以选择两者之一作为来源.

### **如何钦定NowPlaying或者OsuRTDataProvider?**
> 0. 前提Sync插件目录有你想依赖的插件文件
> 1. 打开config.ini,找到`[OsuLiveStatusPanelPlugin.OsuLiveStatusPanelPlugin]`配置节
> 2. 如果你想选择ORTDP,请设`AllowUsedOsuRTDataProvider`为1,另外`AllowUsedNowPlaying`为0
> 3. 同样的,如果你想选择NP,请设`AllowUsedNowPlaying`为1,另外一个为0

### **两者之间有啥区别呢?**
ORTDP:
* 能输出MOD
* 能精确获取铺面
* 能选图时也能输出铺面信息
---
* 可能不稳定

NP:
* 能获取铺面(还不一定对,因为只有artist/title/diff可以搜寻)
---
* 要开启屙屎选项中MSN功能(会和o!StreamCompanion冲突)