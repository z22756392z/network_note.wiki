### end to end transport quality

|O------O------O-----O|

///////////////////////-----<end to end
	
透過『IP位址』與『TCP Port』形成一個『Socket』

此Socket與對方的Socket形成一 個『Socket Pair』進行通訊，

也就是一條的『連線』( one connection )



#### 也負責

* packet loss
* out of order
* packet duplicated



### Protocol
		
* TCP:

連線導向的(Connection Oriented)傳輸協定

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;所謂『連線導向的』(Connection Oriented)傳輸協定，是指

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;在封包傳送之前，必須先經過與對方建立連線之動作，當建

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;立連線成功後，才能開始傳送資料給對方，等資料傳送完畢

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;後，在關閉連線的一種傳輸方式

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;例如平時我們生活中所使用的電話，若是要與對方通話之前

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;，必須先達成連線後，才能彼此進行通話，此屬於『連線導

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;向』(Connection Oriented)的傳輸協定
	
同步傳輸(Synchronous Transmission)

可靠的(Reliable)傳輸協定

較無效率的(Inefficient)傳輸協定

流量控制(Flow Control)
			
* UDP:

fast

TCP的特性剛好與IP與UDP的特性完全相反
	