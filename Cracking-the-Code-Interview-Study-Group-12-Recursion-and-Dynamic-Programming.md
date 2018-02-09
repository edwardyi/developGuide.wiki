### goo.gl/NmVHTr
    >> 有dropbox帳號可以登入
        >>> paper.dropbox(共筆服務)
        >>> syntax highligh
        >>> presentation(簡報模式)
    >> https://repl.it/(雲端的IDE)
        >>> 以開啟python3為例(初學者入門，直觀，像pseudocode，比起c來說容易懂)
        >>> 左邊是輸入環境/右邊是interpreter或shell
        >>> 有登入可以custom url(可命名成有意義的字)
        >>> 最近支援Internet Access(可以直接寫爬蟲抓線上資料)
        >>> 登入後可以fork到自己的帳戶去
        >>> 改變一個字元就會自動存下來
    >> Fibonacci Numbers為例
        >>> 每一個數列是前兩項的和
        >>> 第N項(一般是第一項)
        >>> from time import time:引用記錄時間的函式庫
        >>> 時間的差異也要取決於伺服器的忙碌狀況(31項的時候已經很慢了)
        >>> 速度比較慢(也有可能會超過堆疊的限制)
            >>>> 呼叫兩個書，堆上去又要把他移掉
        >>> recursive效率差，但漂亮
            >>>> 有些一樣的東西又重複算
            >>>> big O n的2次方(樹狀結構)
            >>>> exponential，無法忍受的執行速度(14 sec)
            >>>> cache算過的東西比較快
        >>> DP的概念(把他存下來)  
            >>>> 把用array來記錄下來(比較有效率，也可以用list去存)
            >>>> 多用一點記憶體來換取效率(空間換取時間)
            >>>> 前兩項(0和1),之後都是0(預設)
            >>>> 初始化一個list
        >>> hanoi tower(不用學程式，也可能會接觸)
            >>>> 解法簡單，沒有搞懂邏輯也解的開
        >>> 最大公因數
            >>>> a,b兩數的最大公因數(輾轉相除法)
            >>>> gcd(a,b) = gcd(b,a%b)
            >>>> %是求餘數(mod)
#### [8.1題](https://github.com/careercup/CtCI-6th-Edition-cpp/blob/master/chapter-8-recursion-and-Dynamic-Programming/8-1-Triple-Step.cpp)
       >>> 解說:
            >>>> 小孩上樓梯，1、2、3步，幾種數字，幾種方法(幾種可能的走法)
            >>>> 解法容易:高中排列組合(不盡相異物直線排列)
       >>> 遞迴寫法:比較簡單，但不是寫程式的好方法
            >>>> 一次最多走三步，最後會把一加回去
#### [8.5題](https://github.com/careercup/CtCI-6th-Edition-cpp/tree/master/chapter-8-recursion-and-Dynamic-Programming)
      >>> 遞回的方式去解
           >>>> 要求最少的執行次數
           >>>> 先假設兩個數X和Y
           >>>> X*Y(加、減、除、shift)
           >>>> X>Y，大的數字當base
           >>>> 往左shift就是乘2
