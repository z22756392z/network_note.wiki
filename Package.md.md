封包:

(H)header: 一些必要的資料 像是資料用什麼方式壓縮
(r)trailer: 錯誤檢查碼
data: payload
```
Application layer				|AP| data

Presation   layer			     |PH| _data__  	   

Session     layer			 |SH| ___data____

Transport   layer		      |TH| _____data_____

Network     layer		   |NH| _______data______

Data link   layer		|DH| _________data_______|Dr|

Physical    layer	    	__________bit_string_________
```

------------------------------------------------------------------------------------
Preamble 接收端 調整時脈用的
```

								TCP 	payload
								---------------
								segment packet

				 			IP	TCP     payload
							-----------------------

				enthernet	IP	TCP     payload	    FCS		
				-----------------------------------------------
		entherent{
			    Destination MAC address,
			    Source MAC address,
			    Etype or Lenth/Eytpe
			 }  
			 note:  Etype (0800: IP, 0806:arp) , length <= 1518     Etype > 1518
```
```
Etherent 2.0	Preamble	enthernet	IP	TCP     payload	    FCS
		---------------------------------------------------------------
		8	  14	20	20	1460	    4	(6+6+2+46+4=64   6+6+2+1500+4=1518     64 bytes <= ethernet frame <=1518 bytes)				   
```		
```
IEEE 802.3	Preamble  SDF	enthernet	IP	TCP     payload	    FCS
		---------------------------------------------------------------
		7	  1	14	20	20	1460	    4			     
```


封包傳輸:

如果是大型資料 會被分為(segment) 
其中MSS(maximum segment size)默認是1460byte
而MTU( maximum transmission unit) 默認是1500 byte
```
'Cuz:
	ethernet	IP		TCP/UDP			payload			FCS
	|----------------------------------------------------------------------------------|
	Ethernet frame訊框  1518byte	
	|----------|                                                             |---------|
	 6+6+2 byte								  4 byte
		   |-------------------------------------------------------------|
			MTU 1500 byte
		   |---------------||-----------------|
			20 byte		20 byte
						      |--------------------------|
							packet 封包 1460 byte

```
而資料一次傳送的資料愈大型 愈容易受到干擾 所以我們可以通過更改MTU資料一次傳送的大小
像是1500byte 分割成 1000byte 和 500byte 分別傳送兩次
但同樣的我們爭搶資源的次數變多

