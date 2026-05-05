# BeepPlayer
透過調用 Windows 底層 API (kernel32.dll 中的 Beep 函式)，將電腦蜂鳴器轉化為 8 個音階的電子琴。本程式具備 動態介面縮放 功能，控制項會隨視窗大小自動調整比例，提供良好的視覺適應性。

執行說明
點擊琴鍵：按下畫面中的按鈕（btn1~btn8），程式會根據按鈕索引值觸發對應頻率（523Hz ~ 1046Hz）的系統蜂鳴聲。

自動縮放：隨意拉伸視窗邊框，琴鍵按鈕將自動根據當前視窗比例計算並重新定位與改變大小。

安全結束：點擊關閉時會彈出確認視窗，避免誤觸導致程式中斷。
<img width="645" height="256" alt="image" src="https://github.com/user-attachments/assets/abb2ea08-2355-403c-931e-66304890d4af" />
