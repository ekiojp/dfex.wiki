## Server without retransmission need it

```
(dfex-server) root@server:/home/pi/dfex/dfex-server# ./dfex-server.py -i eth0 -d dat.dom -c ctl.dom
 ____  _____ _______  __
|  _ \|  ___| ____\ \/ /
| | | | |_  |  _|  \  /
| |_| |  _| | |___ /  \
|____/|_|   |_____/_/\_\


Author: Emilio / @ekio_jp
Version: 1.0

INFO: Listening....
INFO: File ID: d3 (filename: passwd)
INFO: Fiel ID: d3 (CRC32: 60e4d317)
```

## Server with retransmission requested

```
(dfex-server) root@server:/home/pi/dfex/dfex-server# ./dfex-server.py -i eth0 -d dat.dom -c ctl.dom
 ____  _____ _______  __
|  _ \|  ___| ____\ \/ /
| | | | |_  |  _|  \  /
| |_| |  _| | |___ /  \
|____/|_|   |_____/_/\_\


Author: Emilio / @ekio_jp
Version: 1.0

INFO: Listening....
INFO: Chunk [708, 743, 1519, 1136, 1561, 858, 572, 1215] missing for File ID: b7
INFO: Chunk [743, 1519, 1136, 1561, 858, 572, 1215] missing for File ID: b7
INFO: Chunk [1519, 1136, 1561, 858, 572, 1215] missing for File ID: b7
INFO: Chunk [1136, 1561, 858, 572, 1215] missing for File ID: b7
INFO: Chunk [1561, 858, 572, 1215] missing for File ID: b7
INFO: Chunk [858, 572, 1215] missing for File ID: b7
INFO: Chunk [572, 1215] missing for File ID: b7
INFO: Chunk [1215] missing for File ID: b7
INFO: File ID: b7 (filename: customer.db)
INFO: Fiel ID: b7 (CRC32: 8e37e29b)
```