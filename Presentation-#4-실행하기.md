## How to build
```bash
$ git clone https://github.com/Holmes1st/OSS_Project.git YOUR_REPO
$ cd YOUR_REPO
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
```

### How to see Kernel Log file
```sh
$ sudo cat /proc/kmsg
```
