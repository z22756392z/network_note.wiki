## Circuit Switching

highest quaility
highest cost

it mean the task is reserved

it mean someone is talking on the same time

it won't be interfered with other.

becasue all the resource are reserved.


However ex:	
	在過年或是同時有很多人在使用時 無法接通
無法建立circuit 但一旦建立就是穩定的(reserved) 直到斷circuit


## Packet Switching

Message are divided into packet(piece).

if you want to send the message which is large you can not send at once time
you need to cut it into many packet.

the one who 搶到 the one who use it
it will not reserved the task everyone can competite the bandwidth.
so when more people high competition the bandwidth wil get small 
their transmission quaility will decrease (collisoin happen)

advangate:
resource link utilization(使用率) is high

# Message Switching

store and Forward,not instant message,not direct, large message(file or some data included)  are divided into packet
```
	Mary-------->Tom (Mary send message to Tom) 
Mary123@yahoo.com-------Tom456@gmail.com


		Mary---->server 1 yahoo.com (not direct)
		
		server 1 yahoo.com -----> server 2 gmail.com	check if there is Tom456@gmail(not instant)
		
		(Yes)
		server 1 yahoo.com------>server 2 gmail.com
		
		(Tom himself go to see the server and get message)
		
```		

## xDSL (Digital Subscriber Line)
	roughly 8KHz
	4KHz	上頻寬(PCM)
	4KHz	下頻寬

many kinds

* famous: ADSL
	下載和上傳不對稱	ex: downlink 12Mbps uplink 1Mbps
	
	it has drawback if you are closer to tele communicatoin office(機房) it is quicker
	if not it is slower.
	
* FTTC and VDSL (光纖 和 VDSL組合 現在社區常用)
	
	機房 --------FTTC(fiber to the curb)------> 光化交接箱(optical switch box) --------VDSL(very high data rate DSL)------> 社區
	

* tele communicatoin base station

 







