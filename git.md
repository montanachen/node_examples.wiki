# 2018.04.05
1. fork    可將他人 github 的專案複製到自己的 github
2. git clone "address"    則將他人 github 的專案複製到自己的硬碟
3. git pull  

 

# 2018.04.04
1. 首次創建新專案, 在本機新增一個目錄 , 或使用既有目錄
2. 在 github 新增一個 repository , 並參照範例操作
3. 在本機目錄執行下列指令
```
PS D:\test> git init
PS D:\test> git add -A
PS D:\test> git config --global user.email "montanachen1112@gmail.com"
PS D:\test> git config --global user.name "montanachen"
PS D:\test> git commit -m "ver001"
PS D:\test> git remote add origin https://github.com/montanachen/Test.git
PS D:\test> git push origin master
```

# 相關指令
```
PS D:\test> git rm package-lock.json  (移除 package-lock.json 這個檔案)
PS D:\test> git log                   (出現版本歷史資料)
commit 3b2c1728bbaa8040cf2c687a7e5cde11c729c0b0 (HEAD -> master, origin/master)
Author: montanachen <montanachen1112@gmail.com>
Date:   Wed Apr 4 12:31:28 2018 +0800
    ver001

commit 790363e9f501728c7bfbb444189af93cf92258cd
Author: montanachen <montanachen1112@gmail.com>
Date:   Wed Apr 4 12:26:08 2018 +0800
    ver001
PS D:\test> git checkout 7903       (切換版本)
PS D:\test> git status
```



