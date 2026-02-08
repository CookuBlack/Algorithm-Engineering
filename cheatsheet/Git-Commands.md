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

### 1. 推送项目

```bash
# 初始化Git仓库
git init
# 添加当前目录下的说有文件
git add .
# 把文件提交到本地仓库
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

### 2. 克隆项目

```bash
# HTTPS方式
git clone https://github.com/你的用户名/仓库名.git
# SSH方式（需配置SSH密钥，免密推送，推荐长期使用）
git clone git@github.com:你的用户名/仓库名.git
```

## 三、文件管理流程

✨**工作区修改文件 → 暂存区 → 本地仓库提交 → 推送到 GitHub 远程仓库**

```bash
# 查看工作区状态（哪些文件修改/新增/删除）
git status
# 简化版状
git status -s

# 将文件添加到暂存区（准备提交）
git add 单个文件路径  # 添加指定文件，比如 git add README.md
git add .              # 添加所有新增/修改/删除的文件
git add 文件夹/        # 添加指定文件夹下所有文件，比如 git add scripts/

# 将暂存区文件提交到本地仓库
git commit -m "提交信息"  # 比如 git commit -m "feat: 新增scripts文件夹，添加常用指令"
# 可选：修改最后一次提交信息（提交后发现信息写错，未推送到远程时用）
git commit --amend -m "修正后的提交信息"

# 将本地提交推送到GitHub远程仓库
git push origin 分支名  # 比如 git push origin main（推送到主分支）
# 首次推送时加-u，后续可直接git push
git push -u origin main
```

> 提交信息规范：`类型: 描述`，比如`feat: 新增功能`、`fix: 修复bug`、`docs: 修改文档`、`refactor: 重构代码`

## 四、分支管理

```bash
# 查看所有分支（本地+远程，*标记当前所在分支）
git branch -a
# 仅查看本地分支
git branch

# 创建新分支
git branch feature/xxx  # 比如 git branch feature/add-script
# 切换到新分支
git checkout 分支名     # 比如 git checkout feature/add-script
# 创建+切换分支
git checkout -b 分支名  # 比如 git checkout -b fix/bug-xxx
# 新版Git推荐指令（替代checkout，更语义化）
git switch -c 分支名    # 创建+切换

# 合并分支（开发完成后，合并到主分支，先切回主分支！）
git checkout main       # 先切回主分支
git pull origin main    # 先拉取远程主分支最新代码（避免冲突）
git merge 开发分支名     # 比如 git merge feature/add-script（合并到主分支）

# 删除分支（开发分支合并后，删除无用分支）
git branch -d 分支名    # 删除本地分支（已合并的分支）
git branch -D 分支名    # 强制删除本地分支（未合并的分支，谨慎使用）
# 删除远程分支（推送到GitHub后，删除远程的开发分支）
git push origin --delete 分支名  # 比如 git push origin --delete feature/add-script

# 拉取远程新分支到本地（别人在GitHub创建了新分支，本地要同步）
git pull origin 远程分支名
git checkout 远程分支名
```

## 五、远程仓库操作指令

```bash
# 查看远程仓库关联信息（地址+别名）
git remote -v
# 关联新的远程仓库（替换原有远程地址，比如仓库地址变了）
git remote set-url origin 新的GitHub仓库地址
# 拉取远程仓库最新代码到本地（同步别人的提交，必做！）
git pull origin 分支名  # 比如 git pull origin main（拉取主分支最新代码）
# 拉取所有远程分支的最新代码（同步全部分支）
git pull --all

# 从远程仓库获取最新代码（不合并，仅下载，高级用法）
git fetch origin
# 添加上游远程仓库（fork别人的仓库后，同步原仓库的最新代码）
# （GitHub协作专属：比如你fork了A的项目，想同步A的最新代码）
git remote add upstream https://github.com/原作者用户名/仓库名.git
# 查看上游仓库
git remote -v
# 拉取上游仓库最新代码
git fetch upstream
# 合并上游仓库主分支到本地主分支
git merge upstream/main
```

## 六、版本回滚与撤销指令

### 1. 未暂存

**工作区修改了文件，还没 git add（未暂存），想撤销修改。**

```bash
# 撤销指定文件的修改（恢复到上一次提交的状态）
git checkout -- 文件名  # 比如 git checkout -- README.md
# 撤销所有工作区的修改（谨慎！所有未暂存的修改都会丢失）
git checkout .
```

### 2. 已暂存

**已经 git add（已暂存），想撤回到工作区。**

```bash
# 撤销指定文件的暂存
git reset HEAD 文件名
# 撤销所有文件的暂存（最常用）
git reset HEAD .
```

### 3. 已提交到本地

**已经 git commit（已提交到本地），未推送到远程，想回滚。**

```bash
# 查看提交日志（获取要回滚的版本号，前7位即可）
git log  # 显示详细日志，按q退出
git log --oneline  # 简化版日志，只显示版本号+提交信息（推荐）

# 回滚到上一个版本，保留工作区修改（可以重新提交，最安全！）
git reset --soft HEAD^
# 回滚到上一个版本，清空工作区修改（谨慎！修改会丢失）
git reset --hard HEAD^
# 回滚到指定版本（替换成你的版本号，比如 git reset --soft a1b2c3d）
git reset --soft 版本号
```

### 4. 已推送到远程

**已经推送到 GitHub 远程，想回滚（谨慎！会覆盖远程提交）。**

```bash
# 先本地回滚到指定版本（--hard，谨慎）
git reset --hard 版本号
# 强制推送到远程，覆盖远程提交（GitHub需要开启强制推送权限）
git push origin 分支名 --force
# 推荐更安全的方式（不会覆盖历史，创建新的回滚提交）
git revert 版本号
git push origin 分支名
```

## 七、标签管理指令

> 标签用于标记项目的**正式版本**，GitHub 上打标签后可创建`Release`，方便用户下载稳定版本。

```bash
# 1. 打标签（轻量标签，适合内部标记）
git tag v1.0.0
# 打附注标签（带说明，推荐，适合正式发布）
git tag -a v1.0.0 -m "v1.0.0 正式版，新增scripts文件夹和常用指令"

# 2. 查看所有标签
git tag

# 3. 将标签推送到GitHub远程（单独推送）
git push origin v1.0.0
# 推送所有标签到远程
git push origin --tags

# 4. 删除本地标签
git tag -d v1.0.0
# 5. 删除远程标签
git push origin --delete tag v1.0.0
```

## 八、实用辅助指令

```bash
# 1. 查看文件修改详情（对比工作区和暂存区的差异）
git diff  # 所有文件
git diff 文件名  # 指定文件

# 2. 查看分支合并历史（可视化，更清晰）
git log --graph --oneline --all

# 3. 清理本地无用的文件（删除未被Git跟踪的文件/文件夹）
git clean -f  # 删除未跟踪的文件
git clean -fd # 删除未跟踪的文件+文件夹（谨慎使用）

# 4. 查看当前Git仓库的根目录
git rev-parse --show-toplevel

# 5. 暂存当前工作区的修改（临时切换分支时用，保存未完成的修改）
git stash  # 暂存修改
git stash list  # 查看暂存的列表
git stash apply  # 恢复最近一次的暂存（保留暂存记录）
git stash pop    # 恢复最近一次的暂存（删除暂存记录，最常用）
git stash drop   # 删除最近一次的暂存记录
```

## 九、GitHub 协作专属指令

如果你想参与别人的开源项目，流程是：`Fork原仓库 → 克隆自己的Fork仓库 → 创建开发分支 → 开发 → 推送到自己的GitHub → 提交PR → 同步原仓库最新代码`。

Fork 原仓库是克隆那一刻的原作者仓库快照。

```bash
# 1. Fork后，克隆自己的仓库到本地（前面已讲）
git clone git@github.com:你的用户名/原仓库名.git

# 2. 添加上游仓库（关联原作者的仓库，用于同步最新代码）
git remote add upstream https://github.com/原作者用户名/原仓库名.git

# 3. 同步原仓库最新代码到本地（开发前必做，避免冲突）
git fetch upstream	# 去原作者仓库（upstream），下载最新的代码更新
git checkout main	# 切换到你的本地主分支
git merge upstream/main	# 把刚才下载的原作者最新代码，合并到你的本地主分支

# 4. 创建开发分支，开发后推送到自己的GitHub（前面已讲）
git checkout -b feature/xxx
git add . && git commit -m "feat: xxx"
git push origin feature/xxx

# 5. 提交PR：在GitHub网页端操作，原作者合并后，你的分支就同步到原仓库了
```

## 附录：

![image-20260207170545370](./assets/image-20260207170545370.png)
