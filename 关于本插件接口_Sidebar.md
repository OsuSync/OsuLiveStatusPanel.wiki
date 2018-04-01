本插件提供一定程度的对外接口可供第三方插件使用.
选图/打图触发事件绑定:
```C#
//in 某方法
EventBus.BindEvent<OsuLiveStatusPanel.OutputInfomationEvent>(OnOLSPOutputInfomationEvent);//绑定

private void OnOLSPOutputInfomationEvent(OsuLiveStatusPanel.OutputInfomationEvent evt)
        {
            if (evt.CurrentOutputType==OutputType.Listen)
            {
                //打完图
                OnClean();
            }
            else
            {
                //开始打图
                OnPlay();
            }
        }
```

主动获取铺面数据(注意一些数据在非打图的时候是没有的,如果没有对应数据会返回null):
```C#
OsuLiveStatusPanelPlugin olsp_plugin = (from plugin in evt.Host.EnumPluings() where plugin is OsuLiveStatusPanelPlugin select plugin).First() as OsuLiveStatusPanelPlugin;

//获取Artist的Unicode名字或者罗马音
string artist=olsp_plugin.GetData("artist_avaliable") as string;

//获取100acc情况下的pp(只能选已经在PPShowConfig.json事先钦定好的acc)
string pp100=olsp_plugin.GetData("pp:100.00%") as string;
```

如果想让第三方程序也能利用此插件,请用[OsuDataDistributeRestful](https://github.com/OsuSync/OsuDataDistributeRestful)插件