KCCacheProxy是一個跨平台的代理程式，可以繞過IP限制(403錯誤)，使用預先準備的快取檔案進入遊戲，因此也能進行魔改。\
由於只是個代理程式，所以能配合其他瀏覽器使用。

# 基本安裝
可參考作者的[影片教學](https://www.youtube.com/watch?v=Dog1zKAAWeI)。

1. 到Tibowl的[release頁面](https://github.com/Tibowl/KCCacheProxy/releases)下載程式 (Windows 選x64版)\
接著安裝到電腦上。

2. KCCProxy會顯示在右下角的系統匣。連按開啟介面，按照下圖中設定:\
勾選Start in system tray\
勾選Bypass checking for gadget updates on gadget server\
按下Import built-in basic cache dump\
最後按下綠色的Save。
![](https://i.imgur.com/KBmiTTH.png)

# Chrome的設定方法
1. Chrome要先烤過餅乾:
在DMM的首頁按下F12，切換到console頁籤，輸入以下程式碼按enter。
```
expires=new Date(+new Date()+31536e6).toUTCString()
document.cookie=`ckcy=1;expires=${expires};path=/netgame;domain=.dmm.com`
```

2. 再設定proxy。\
安裝擴充元件[Proxy SwitchyOmega](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif?hl=zh-TW)，將預設的proxy情景模式按圖調整，之後按下套用選項\
![](https://i.imgur.com/W8v1Rkn.png)

3. 重新啟動瀏覽器，在艦隊Collection的頁面，切換到用proxy連線。\
![](https://i.imgur.com/JEYKBSL.png)

# 配合poi使用

# 配合74式電子觀測儀使用

# 除錯
如果網路正常，proxy或KCCProxy卻無法運作，試著對圖示按右鍵，Restart，並重新啟動瀏覽器。