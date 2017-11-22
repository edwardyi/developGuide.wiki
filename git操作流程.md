1.  bitbucket同步develop和master
1.  vim .git/config(修改origin和master分別對應的路徑)
1.  git pull origin develop(開發環境)
1.  git checkout -b newDemandBranch(開新分支並切到新的分支)
1.  git status(查看檔案修改狀況)
1.  git diff fileA fileB fileC(查看差異)
1.  git add fileA fileB fileC(加入檔案)
1.  git commit -m "新需求修改"
1.  git merge develop(從develop分支出來的在併回去)
1.  git push origin newDemainBranch(依照之前config設定把新分支推回去)

[git一些错误的解决方法](ㄒhttp://halolk.blog.51cto.com/6916369/1304701)