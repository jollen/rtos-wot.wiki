# 安裝

## 1. Ubuntu 14.04

```
$ sudo apt-get install make unrar-free autoconf automake libtool gcc g++ gperf \
    flex bison texinfo gawk ncurses-dev libexpat-dev python-dev python python-serial \
    sed git unzip bash help2man wget bzip2
```

## 2. 下載 Toolchain

```
$ git clone --recursive https://github.com/pfalcon/esp-open-sdk.git
$ cd esp-open-sdk
```

## 3. 編譯 Toolchain

```
$ make STANDALONE=n
```

將 toolchain 路徑加入 ```PATH```:

```
$ export PATH=/home/ubuntu/esp-open-sdk/xtensa-lx106-elf/bin:$PATH
```

## 4. 下載 rtos-wot

```
$ git clone https://github.com/jollen/rtos-wot.git
$ cd rtos-wot
```

## 5. 編譯 blink 範例程式

```
$ cd examples/blink
$ make
```

## Resources

* To skip step 1 to 3, https://static.moko365.com/misc/esp-open-sdk_ubuntu-14.04.tar.gz