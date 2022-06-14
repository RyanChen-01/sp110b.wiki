## 老師提供的學習網站:https://cs.lmu.edu/~ray/notes/gasexamples/

## 組合語言
<pre>
不好學，需要工具(簡單說，就是組合語言好難....)

第1號檔案在unix和linux裡面都是標準輸出

每個平台的組合語言會不同，就算兩台同為x86的機器

verbose-asm :gcc -S --verbose-asm foobar.c -o foobar.o可以產生讓人好懂一點的組合語言

全域變數儲存在資料段，區域變數和參數儲存在記憶體的推疊

x86的推疊從高位置往低位置長，往下為長大

ESP 為32位元的暫存器

RSP 為64位元的暫存器

C語言如果有太多的全域變數會很亂且不好維護
</pre>