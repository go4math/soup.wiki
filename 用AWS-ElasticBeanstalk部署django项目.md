1. Aws账户创建

2. Aws IAM创建User, 需要设置AWSElasticBeanstalkService policy, 并且选择programmatic的方式获取access-id和secret-key(我们需要两样东西使用eb命令行工具 - eb CLI)

3. 按照[AWS文档](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django), 注意添加".ebextentions"文件夹的时候, 这是一个以"."开头的隐藏文件夹, 如果项目里本身有.gitignore文件要求忽视所有隐藏文件, 这个文件夹就会被eb命令无视, 导致设置的django.config没用, 没有有效WSGI路径. 修正办法是要么修改.gitignore文件, 要么添加一个空的.ebignore文件. 当".ebignore"文件存在时, eb命令仅会参考这个文件而无视".gitignore"文件. 参考[这篇AWS文档](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-configuration.html#eb-cli3-ebignore)

4. 按照教程, 我们假定已经来到*Deploy Your Site with the EB CLI*这一步, 需要提一下我自己在Ubuntu18.04上的python3.6的venv中pip freeze出来的requiresments.txt里有一行"pkg-resources==0.0.0", 这一行其实蛮多余, 可以删掉(optional). 接下来也默认大家已经装好`awsebcli`, 注意这个不要安装在venv里, 而且因为只能用pip install awsebcli --user的方式安装, 需要把~/.local/bin也添加到PATH里(我放在了.bashrc里), 不然系统找不到这个命令. 终于来到关键一步, `eb init -p python-3.6 <app-name>`

5. 命令行会问你要不要为instance设置SSH, 请务必选择yes, 因为我们需要这个ssh私钥去登录aws eb django程序运行的EC2实例中, 调试程序和运行django-admin shell.(下面就有一个坑是靠登录ec2实例解决的) 系统还问你需不需要passphrase, 这个不设置也可以.

6. 输入你希望叫的私钥名字, 然后私钥默认会保存在~/.ssh/中(请务必保存好), 然后公钥保存在默认的region中, 我的显示保存在us-west-2中. 当我登录AWS management console的EC2界面, 更改region到us-west-2, 会在network & security下的keypair中看到列出来的公钥. 因为启动eb时没有添加"-r <region>"选项, 因此实例都会默认生成在us-west-2区域里. 

7. init完成后, 按教程继续"eb create <env-name>", 创建app运行的环境. 这一步没有什么要做的, 等它运行完成就好了, 不过我中间出了一个error是关于sqlite版本的, 但是不影响后续动作. 完成之后"eb status"获取CNAME, 添加到app/settings.py中的ALLOWED\_HOST里, 就可以部署了"eb deploy".

8. 完成之后, 就可以"eb open"访问了. 不过我的app(就是一个django 2.2.8版本的原始骨架)显示500, 而且我不知道为什么和如何解决. 由于eb实例创建成功还会一起生成EC2实例, 私钥的用处就在这里, 去EC2界面找到新生成的instance, 复制它的链接, "ssh -i .ssh/<your-priviate-key> ec2-user@<link-address>"就可以登录ec2了. django项目默认运行在/opt/python/current里, current下面有两个子文件, 一个是app文件夹, 是你的项目代码, 一个是env文件, 向环境提供环境变量. 同时还需要先启动/opt/python/run/venv. 启动好venv, 然后". /opt/python/current/env", 再进入current/app下, 用python manage.py check命令检查, 发现django要求默认的sqlite版本在3.8及以上, 但是ec2环境的sqlite只有3.7, 因此程序出现了improperlyConfiguredError.

9. 这个时候就可以参考教程的下一篇"Adding a database". 基本上按照教程做可以了. 务必要记住自己设置的username和password. 然后修改settings文件, 重新deploy就可以了. 我的app就可以成功显示了. 这里需要多提一句, 我创建的是mysql, 因此对应的management console里rds instance也会一起增加一个. 如果希望terminate eb environment, 不要先删除rds, terminate eb环境, rds会自动删除. 要是先删掉了rds, 可就无法终结eb环境了, 除非重新创建一个同名rds再终结环境(参考[这个回答](https://stackoverflow.com/questions/50707675/aws-elastic-beanstalk-environment-termination-failing-due-to-non-existent-rds), 不多说了, 都是泪). 而且能够直接登录到ec2实例的好处还在于, database migration更方便一些, 不然还要写config文件再deploy, 也不能和shell交互.

补充信息: Soup的数据库需要utf-8支持, 我在页面输入中文, 每次都显示保存成功, 但是重新读取又变成了"???", 对了, 记住创建的对应的rds实例的security group, 添加一个inbound规则, tcp/3306/, 可以选择任意ip或限制为自己的ip, 这样可以命令行登录数据库. 尽管我按照[AmazonRDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.html)文档去修改了parametergroup, 把charset相关的选项都设置成了ut8mb4, 然后reboot rds, 或是登录rds(mysql -H <rds-address> -u <your-username> -p <your-password>)去ALTER database, 都不能成功保存或显示中文. 明明是utf8字符, mysql还是会warn我是invalid string value. 最后的最后, 找到了这个[答案](https://stackoverflow.com/a/42264486)每张表去修改, 终于能够成功保存中文字符了(虽然具体原理还不明白).

之后有空再补充一下用AWS Simple Email Service好了.(django-ses是一个使用 AWS SES的 email backend, 我试了一下, 似乎不如直接在AWS SES上设置SMTP的账户和密码方便), 因此那样可以直接按Django的mail设置使用EMAIL_HOST, EMAIL_PORT, EMAIL_HOST_USER, EMAIL_HOST_PASSWORD, EMAIL_USE_TLS, 不用额外多一道工序. 不过初始阶段只能在沙盒模式下运行, 发送邮件到验证过的邮箱地址.

关于Debugging, 我在eb的文档里找到了[Aws X-ray](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-configuration-debugging.html), 不过不知道好不好用.
