## RTS/CTS/ACK


Packet size > RTS threshold: RTS/CTS/Data/ACK

Packet size < RTS threshold(2347): DATA/ACK

802.11 mac frame size <= 2346 bytes

802.3 mac frame size is between 64 and 1518 bytes



---------
## RTS/CTS 是否開啟tips

Monitor the wireless network for collisions

```
    If there are a large number of collisions and users are far apart, then activate the RTS/CTS in user setup screens. 
After an RTS frame is received from a user’s radio NIC, the access point will respond with a CTS frame.
```

Check user mobility

```
   A highly mobile user can remain hidden for a short time period during testing, 
then get closer to other stations most of the time. If collisions occur between users within range of each other, 
the issue may be the result of RF interference or high network utilization.

```
Check for hidden station problem

```
   In several instances, enabling RTS/CTS in the access point is of no use if the hidden station issue doesn’t exist from the access point perspective.
 All stations with valid associations are in range and not hidden from the access point; 
forcing the access point to implement the RTS/CTS connection will reduce throughput. 
That’s why a network administrator is recommended to focus on using RTS/CTS in the NICs to improve network performance. 
If there is no hidden node problem, then changing the threshold may not improve performance.

```


Fragmentation length 控制封包大小 切割界線

Packet size > Fragmentation length 500

-> Packet fragmentation

-------1000-------

--500---  ----500---


如果當網路好 大封包 傳的效率當然比較好

但當今天網路差時 大封包 就有比較高的傳輸失敗 這時效率就會下降 用小封包
相較之下雖比大封包小但較機率高 