KCCacheProxy是一個跨平台的代理程式，可以繞過IP限制(403錯誤)，使用預先準備的快取檔案進入遊戲，因此也能進行魔改。\
由於只是個代理程式，所以能配合其他瀏覽器或輔助程式使用。\
![](https://i.imgur.com/xIJCZiF.png)

# 基本安裝
可參考作者的[影片教學](https://www.youtube.com/watch?v=Dog1zKAAWeI)。

1. 到Tibowl的[releases頁面](https://github.com/Tibowl/KCCacheProxy/releases)下載程式 (Windows 選x64版)\
接著安裝到電腦上。

2. KCCProxy會顯示在右下角的系統匣。連按開啟介面，按照下圖中設定:\
勾選Start in system tray\
勾選Start up with system開機自動啟動\
勾選Bypass checking for gadget updates on gadget server\
按下Import built-in basic cache dump匯入最小化快取\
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

4. 如果你有使用KC3：在KC3設定裡面取消勾選「使用代理繞過區域限制」。
![](https://i.imgur.com/3RQbPd9.png)

# 配合poi使用
1. 基本設定裡設定DMM地區Cookie
![](https://i.imgur.com/Mtcmj9L.png)
2. 設定網路代理，埠調整為8081，這樣poi就會走KCCP的代理，重新載入遊戲。
![](https://i.imgur.com/kyLVoWn.png)

# 配合七四式電子観測儀使用
左上角「ファイル」，按「設定」。\
「ポート」填8081，並勾選「システムプロキシを利用」，按OK後重新啟動七四式。
![](https://i.imgur.com/LxeH8jS.png)

# 除錯
KCCP的介面會顯示log，可查看是否正常運作。\
![](https://i.imgur.com/r50XS5w.png)\
如果網路正常，proxy或KCCProxy卻無法運作，試著對KCCProxy的圖示按右鍵，Restart，並重新啟動瀏覽器。\
如果使用魔改，圖片卻沒有變化，請試著刪除瀏覽器快取。