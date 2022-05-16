# 第一周

## 理論摘要

系統軟體(system software):給程式設計師用的軟體 

系統程式設計(system programming):系統相關的程式設計,eg:作業系統、電腦系統 

1. 作業系統相關主題:行程管理、執行緒、行程通訊、並行控制、記憶體管理、檔案輸出入、驅動程式 
 
2. 電腦系統相關主題:組合語言、C語言、嵌入式系統 

gcc 為本學期用的編譯器

支援**c,c++**,java,go.....(c,c++為大宗)

支援處理器:x86,arm,RISC-V

組譯方式為兩階段

## gcc 語法(c++則把gcc改g++即可)

```
 gcc hello.c -0 hello
 ./hello
```
## gcc執行方法(組合語言)

### 直接編譯連結(直接從c語言，經過編譯、組譯、連結，產生執行檔)

```
$ gcc main.c sum.c -o run
$ ./run
```

## 產生組合語言(只做編譯便組合語言，不組譯，也不連結)

```
$ gcc -S main.c -o main.s
$ gcc -S sum.c -o sum.s
```

### 組譯後連結(main.c和sum.s分別做編譯、組譯，產生目的檔，再將兩者連結

```
$ gcc main.c sum.s -o run
$ ./run
sum(10)=55
```

### 產生目的檔(只編譯不輸出，產出二進位目的檔，可不經過組合語言)

```
$ gcc -c sum.c -o sum.o
$ gcc -c main.c -o main.o
```

### 連結目的檔

```
$ gcc main.o sum.o -o run
$ ./run
```
## gdb(除錯器)

### 用法

```
$ gcc -g fact.c -o fact.o
$ gdb fact.o
```

### gdb 指令

```
r: run
n: next  (空白也行)
p: print (p x=1 會把 x 設成 1 後再印出)
b:break
```

