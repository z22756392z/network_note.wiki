# steps to debug network

## 1. ping 127.0.0.1


"Internet" is made up of lots of protocol.

a protocol:	 a standard for people to follow. For if we use different lanuage it is hard to communicate. Therefore protocols are needed.

TCP/IP:(as mention before, there are lots of)

	IP:	internet protocal.	Find a suitable path to communicate.

	˙Addressing
	˙routing
	IP{	IPv4	32bits		per 8 bits a comma
	
		11111111.11111111.11111111.11111111

		IPv6	128bits		per  bits a comma


	TCP:	transmission control protocal.
	
	˙end to end service(process to process)

ping 127.0.0.1 ---->loopback ------>a virtual interface
ping 127.0.0.1 <----loopback

(to make some of id proctocal can work correctly if you can't see any reponse , maybe you are missning file or your TCP file is corrupted)


## 2. ping 網卡IP (確認網路卡好壞  如果被ping的網路卡沒有回應是網路卡的問題)

## 3. ping default gateway(確認ROUTER區域網路)
如果network address(網路位置)在不同的地方就需要經過 default gateway (Router)

network address (private network (私有ip)) :  192.168.1/24

/24 -> 24's 1 ->11111111.11111111.11111111.00000000 ->255.255.255.0


	IPv4		192.168.  1.  1
	Mask(AND	255.255.255.  0
	--------------------------
	address 	192.168.  1.  0
	
	
	ex: 	IPv4 192.168.  1.  9 			IPv4 192.168.  1.  9	11000000.10101000.00000001.000001001
			IPv4 192.168.  1.  1 			IPv4 192.168.  1.  1	11000000.10101000.00000001.000000001
			mask 255.255.255.  0			mask 255.252.255.  0	11111111.11111100.11111111.000000000
			
			same network address			different	network address
	

private network <---> netowkr address translator <---> public network

## 4. ping 8.8.8.8(DNS伺服器IP位址)

## 5.ping tw.yahoo.com(dns server有問題)
