# Welcome to the FakeSniff6 wiki!

***

## Examples for _fakesniff.py_

### To understand the usage

```sh
python3 fakesniff.py -h
```

### An example for executing _fakesniff.py_ with specified directory, UCC log, and the handle to be interpreted

```sh
python3 fakesniff.py -d  ../../Downloads/00178055/LOC-6.3.1.4_24G-To-WFA -f log_LOC-6.3.1.4_24G.log -i "192.168.250.96:9999" -o "192.168
.239.136"
```

<details>
<summary>Sample output</summary>

```sh
user@LLIU-LAP1:/mnt/c/Users/lliu/source/FakeSniff6$ python3 fakesniff.py -d  ../../Downloads/00178055/LOC-6.3.1.4_24G-To-WFA -f log_LOC-6.3.1.4_24G.log -i "192.168.250.96:9999" -o "192.168
.239.136"
Connected to 192.168.239.136:69.
Pushing '_LOC_6314' to the remote host...
Communicating with 192.168.239.136:59301.
Transfer complete, 542172 bytes (1592.26 kB/s)
Pushing '_LOC_6314_FTMR_enc' to the remote host...
Communicating with 192.168.239.136:40786.
Transfer complete, 156204 bytes (1022.45 kB/s)
state: True;statistics: {'consistent': 112, 'inconsistent': 1, 'malformed': 1, 'omitted': 4}
user@LLIU-LAP1:/mnt/c/Users/lliu/source/FakeSniff6$
```

</details>

### An example for executing _fakesniff.py_ with specified directory, and UCC log; the handle will be retrieved automatically

```sh
python3 fakesniff.py -a -d  ../../Downloads/00178055 -o "192.168.239.136"
```

<details>
<summary>Sample output</summary>

```sh
user@LLIU-LAP1:/mnt/c/Users/lliu/source/FakeSniff6$ python3 fakesniff.py -a -d  ../../Downloads/00178055 -o "192.168.239.136"
Connected to 192.168.239.136:69.
Pushing '_LOC_6314' to the remote host...
Communicating with 192.168.239.136:49469.
Transfer complete, 542172 bytes (1707.15 kB/s)
Pushing '_LOC_6314_FTMR_enc' to the remote host...
Communicating with 192.168.239.136:41968.
Transfer complete, 156204 bytes (1651.65 kB/s)
dir: "../../Downloads/00178055/LOC-6.3.1.4_24G-To-WFA"; fn: "log_LOC-6.3.1.4_24G.log"; suffix: ".pcapng.gz"; state: true; statistics: {'consistent': 112, 'inconsistent': 1, 'malformed': 1, 'omitted': 4}
user@LLIU-LAP1:/mnt/c/Users/lliu/source/FakeSniff6$
```

</details>

