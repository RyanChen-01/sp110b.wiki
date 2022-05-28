上課連結:https://www.facebook.com/ccckmit/videos/2738410292969713(13:50)
## c語言的盲區
### malloc : 分配多容易產生記憶體空隙，導致分配速度變慢，並容易造成malloc失敗(c語言的函式庫大都用不到malloc)
### 原因:已經在函式外分配好了   >>   採<無動態分配>的_<靜態>_呼叫該函數   >>   然而並不是所有都該用<靜態>，只是這樣速度比較快
除了malloc外，還有calloc、realloc及c++的new等等皆不要用
