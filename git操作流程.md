> bitbucket同步develop和master
> vim .git/config(修改origin和master分別對應的路徑)
> git pull origin develop(開發環境)
> git checkout -b newDemandBranch(開新分支並切到新的分支)
> git status(查看檔案修改狀況)
> git diff fileA fileB fileC(查看差異)
> git add fileA fileB fileC(加入檔案)
> git commit -m "新需求修改"
> git merge develop(從develop分支出來的在併回去)
> git push origin newDemainBranch(依照之前config設定把新分支推回去)