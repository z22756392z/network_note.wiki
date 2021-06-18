Beside IP address, what kind of information that is needed for a computer to get access to http://www.google.com?

Network mask(網路遮罩: 可以用來判斷目的端和來源端是否在同一個區域網路 如果是在同一個區域網路 可以直接傳送 如果不在同一個區域網路 則需要透過路由器傳送) 
```	
	192.168.   1.00
AND)	255.255.255.0
----------------------------------
	192.168.   1.0
```

它的結果就像是 身分證 如果運算完 都是同一個值 代表在同一個節點
同個地方可以直接傳送S

Default Gateway(Router)(預定路由器)

DNS(8.8.8.8, 8.8.4.4, 1.1.1.1, 9.9.9.9)