# Git 实践学习记录

## 一、学习资料来源
1. Git 官方文档：https://git-scm.com/doc
2. 菜鸟教程 Git：https://www.runoob.com/git-tutorial.html
3. GitHub 官方帮助文档：https://docs.github.com/zh

## 二、实践流程
1. 安装 Git：从官网下载 Git 2.54.0 版本并完成安装
2. 配置 Git：使用 git config 配置用户名和邮箱
3. 创建本地仓库：执行 git init 初始化 git-practice 仓库
4. 关联远程仓库：在 GitHub 创建公开仓库并与本地关联
5. 代码提交：完成 3 次 commit 并 push 到远程仓库

## 三、提交记录说明
1. 第一次提交：创建 README.md 实践记录文件
2. 第二次提交：添加 test.py 测试代码文件
3. 第三次提交：完善 README 实践过程记录

## 四、遇到的问题及解决方法
### 问题 1：git push 报错 SSL certificate problem
原因：国内网络访问 GitHub 出现 SSL 证书验证失败
解决：执行 git config --global http.sslVerify false 关闭证书验证后成功推送

### 问题 2：git push 报错 src refspec main does not match any
原因：本地分支是 master，而命令使用了 main 分支名称
解决：使用正确命令 git push origin master 完成推送

## 五、Git 学习心得
通过本次实践，我掌握了 Git 的安装、环境配置、本地仓库创建、远程仓库关联、代码提交与推送等核心操作。
Git 是非常强大的版本控制工具，能够有效管理代码修改历史，方便个人开发与团队协作，是编程学习中必须掌握的基础技能。
后续会继续学习分支管理、版本回退等高级功能。