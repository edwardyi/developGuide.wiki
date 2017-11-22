# 原則 
 * 有新的需求就開一個新的分支處理(checkout出新的分支)
 * 保留master和develop與up-stream進行同步
 * 當沒有同步程式進行Push時，先備份原分支，以供之後對照檔案異動使用
 * 完成程式修改與添加(add)後，先同步develop再merge回develop
 * 多使用branch和status，確認目前分支和異動狀態
 * 針對異動做merge

## Pull時機

 * 開新分支前
 * merge前

## 說明
 * 分支會記錄檔些檔案異動的狀況
 * 不要害怕犯錯頂多回到上一個commit狀態，本地有異動後的結果

***

1.  bitbucket同步develop和master
1.  vim .git/config(修改origin和master分別對應的路徑)
1.  **git pull origin develop(開發環境)**
1.  git checkout -b newDemandBranch(**開新分支**並切到新的分支)
1.  git status(查看檔案修改狀況)
1.  git diff fileA fileB fileC(查看差異)
1.  git add fileA fileB fileC(加入檔案)
1.  git commit -m "新需求修改"  
1.  **git pull origin develop(開發環境)**
1.  git merge develop(從develop**分支**出來的在併回去)
1.  git push origin newDemainBranch(依照之前config設定把新分支推回去)

[git一些错误的解决方法](http://halolk.blog.51cto.com/6916369/1304701)