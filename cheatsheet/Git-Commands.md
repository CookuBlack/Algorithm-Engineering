# Git-Commands

## 一、首次配置 Git

```bash
# 配置全局用户名
git config --global user.name "YourGitHubUsername"
# 配置全局邮箱
git config --global user.email "your-github-email@xxx.com"
# 查看全局配置
git config --global --list
# 简写：git config --global -l
# 查询单个配置项
git config --global --get 配置项名称
```

> **删除某个全局配置项**
>
> ```bash
> # 删除指定的全局配置项
> git config --global --unset 配置项名称
> # 删除该配置项的所有全局值
> git config --global --unset-all 配置项名称
> ```

## 二、项目初始化

### 推送项目

```bash
# 初始化Git仓库
git init
# 添加当前目录下的说有文件
git add .
# 把文件 “正式存入” Git 仓库
git commit -m "first commit"
# 把当前默认分支重命名为 main
git branch -M main
# 关联GitHub远程仓库
git remote add origin https://github.com/你的用户名/仓库名.git
# 查看是否关联成功
git remote -v
# 推送项目到远程仓库
git push -u origin main
```

### 克隆项目

```bash
# HTTPS方式
git clone https://github.com/你的用户名/仓库名.git
# SSH方式（需配置SSH密钥，免密推送，推荐长期使用）
git clone git@github.com:你的用户名/仓库名.git
```

