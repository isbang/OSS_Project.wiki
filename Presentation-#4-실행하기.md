## How to build
```bash
$ git clone https://github.com/Holmes1st/OSS_Project.git
$ cd OSS_Project/key-logger
$ sudo make             # you need root permission
```

## How to run

```bash
$ # Keylogger enable
$ sudo ./klg_load.sh    # you need root permission
```

```bash
$ # Keylogger disable
$ sudo ./klg_unload.sh  # you need root permission
```

### How to see Keyloger file
```sh
$ cat /dev/klg
      or
$ ./test/example/client.py 127.0.0.1 31337
```

### How to see Kernel Log file
```sh
$ sudo cat /proc/kmsg
```
### 시연 영상
<img src="https://github.com/Holmes1st/OSS_Project/blob/64a6f78d95126e5ea564395844fe77eab616825c/images/how_to_use.gif?raw=true" width='1000'>

<p align="right">
[NEXT<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Next_Arrow.svg/2000px-Next_Arrow.svg.png" width="40" align=right>](https://github.com/Holmes1st/OSS_Project/wiki/Presentation-%235-%EC%8B%A4%ED%8C%A8%ED%95%9C-Caps-Lock-%EA%B8%B0%EB%8A%A5)
