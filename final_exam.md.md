選擇題  

1.240.3.3.3 是那一類的位址(a) A  (b)B  (c)C  (d)D  (e)E 

&emsp;A:(e)E 

&emsp;`Cuz:  E位址:  240~255	 

填充題 

1.乙太網路訊框最大長度為( 1518  )bytes,最小長度為( 64 )bytes. 

2.一個class C網路最多可以提供多少台主機位址(  1~254 = 254  ) 

3.IPv4的位址長度為( 32 )bits; IPv6的位址長度為( 128 )bits 

4.IEEE 802.11g所使用的頻率為( 2.4  )GHz 

5.常見的無線網路的加密機制為(  WEP   )和(  WPA/WPA2    ) 

 

簡答題 

1.何謂CSMA/CD?  

&emsp;listen before send, 再傳送封包之前會先監聽有沒有其他封包正在傳送如果有再等一下 然後再聽 如果沒有才送

2.何謂CSMA/CA? 

&emsp;會先送出RTS封包 如果對方有回應CTS代表可以傳送 而如果過了一段時間CTS沒有接收到 會再重送一次RTS封包給要傳送的對象

3.請問在192.168.10.0/24網路下,192.168.10.1要傳送資料到192.168.10.2需要透過default gateway轉送嗎?為何?如果要送到192.168.11.3情況為何?

&emsp;/24->11111111.11111111.11111111.00000000 -> 255.255.255.0 (mask

&emsp;192.168.10.1 & 255.255.255.0 -> 192.168.10.0(network address

&emsp;192.168.10.2 & 255.255.255.0 -> 192.168.10.0(network address

&emsp;&emsp;A:不需要因為network address 一樣

&emsp;192.168.11.3 & 255.255.255.0 -> 192.168.11.0(network address

&emsp;&emsp;A:要傳送到default gateway然後再傳送 因為network address 不一樣(192.168.10.0 != 192.168.11.0

4.請把192.168.10.0/24這個網路切割成8個子網路,請問切割後每個子網路位址,廣播位址,network mask,可用IP範圍為何?

&emsp;256/8 = 32

&emsp;192.168.10.0(network address),  &emsp;&emsp;192.168.10.31&emsp;&emsp;0~31 = 32(1

&emsp;192.168.10.32(network address), &emsp;&emsp;192.168.10.63&emsp;&emsp;32~63 = 32(2

&emsp;192.168.10.64(network address), &emsp;&emsp;192.168.10.95&emsp;&emsp;64~95 = 32(3

&emsp;192.168.10.96(network address), &emsp;&emsp;192.168.10.127&emsp;&emsp;96~127 = 32(4

&emsp;192.168.10.128(network address),&emsp;&emsp;192.168.10.159&emsp;&emsp;128~159 = 32(5

&emsp;192.168.10.160(network address),&emsp;&emsp;192.168.10.191&emsp;&emsp;160~192 = 32(6

&emsp;192.168.10.192(network address),&emsp;&emsp;192.168.10.221&emsp;&emsp;192~221 = 32(7

&emsp;192.168.10.224(network address),&emsp;&emsp;192.168.10.255&emsp;&emsp;224~255 = 32(8


5.請把192.168.20.0/24和192.168.21.0/24合併,請問合併後的網路位址,廣播位址,network mask,可用IP範圍為何? 

&emsp;192.168.|20|.0 &emsp;192.168.|21|.0&emsp;20和21只差一是連續 &emsp;&&

&emsp;可以2整除20 &emsp;&& 

&emsp;合併的數量是偶數 =>可以合併



&emsp;192.168.0001010|0.00000000

&emsp;192.168.0001010|1.00000000

&emsp;network address&emsp;host

&emsp;11111111.11111111.1111111 0.00000000=>255.255.254.0(mask

&emsp;192.168.0001010.00000000(network address

&emsp;192.168.0001011.11111111(broadcast address

&emsp;IP range: 192.168.0001010.00000000~192.168.0001011.11111111 => (2^9-2 = 512 = 510


6.請解釋broadcast domain跟collision domain 

&emsp;對於廣播能能傳到的範圍叫做broadcast domain 而broadcast並不受到switch & bridge的阻絕 他會直接傳送到其他連接埠

&emsp;collision domain就是當丟出封包時會和那些裝置產生碰撞那些裝置就是相同的collision domain

&emsp;像是橋接器與交換器均會有MAC Address Table 

&emsp;其中會記錄哪個網路位址(MAC address)位於哪一區段的資料，故能分割成獨立的碰撞領域

 