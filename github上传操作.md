# 配置身份信息

```c
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

# 仓库初始化与绑定

```c
# 在当前工程文件夹内初始化档案室
git init

# 绑定远程仓库网址（只需绑定一次）
git remote add origin https://github.com/你的用户名/你的仓库名.git
```

# 上传

```c
# 1. 记录变更：将所有修改过的文件加入待上传列表
git add .

# 2. 写备注：为本次修改打上版本标签并说明改了什么
git commit -m "这里写你的备注内容（例如：更新了GPIO驱动）"

# 3. 上传：把本地记录推送到 GitHub 云端
git push
```

