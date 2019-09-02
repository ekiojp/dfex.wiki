## DFEX Client without retransmission need it

```
(dfex-client) root@client:/home/pi/dfex/dfex-client# du -hs /etc/passwd
4.0K    /etc/passwd
(dfex-client) root@client:/home/pi/dfex/dfex-client# time ./dfex-client.py -dns 10.10.10.1 -i eth0 -d dat.dom -c ctl.dom -f /etc/passwd
 ____  _____ _______  __
|  _ \|  ___| ____\ \/ /
| | | | |_  |  _|  \  /
| |_| |  _| | |___ /  \
|____/|_|   |_____/_/\_\


Author: Emilio / @ekio_jp
Version: 1.0

INFO: Filename: /etc/passwd (File ID: d3)
INFO: File ID: d3 (CRC32: 60e4d317)
INFO: Check 5 seconds retransmission (File ID: d3)

real    0m17.518s
user    0m5.684s
sys     0m0.174s
```

## DFEX Client with retransmission requested

```
(dfex-client) root@client:/home/pi/dfex/dfex-client# du -hs customer.db
120K    customer.db
(dfex-client) root@client:/home/pi/dfex/dfex-client# time ./dfex-client.py -dns 10.10.10.1 -i eth0 -d dat.dom -c ctl.dom -f customer.db
 ____  _____ _______  __
|  _ \|  ___| ____\ \/ /
| | | | |_  |  _|  \  /
| |_| |  _| | |___ /  \
|____/|_|   |_____/_/\_\


Author: Emilio / @ekio_jp
Version: 1.0

INFO: Filename: customer.db (File ID: b7)
INFO: File ID: b7 (CRC32: 8e37e29b)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)
INFO: Check 5 seconds retransmission (File ID: b7)

real    4m24.994s
user    0m34.532s
sys     0m6.903s
```