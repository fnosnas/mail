1.Cloudflare，进入“计算 → Workers 和 Pages”，点击“创建应用程序”，选择从 Git 仓库导入，使用 GitHub 继续

2.展开高级设置，在根目录或路径一栏填入 mail-worker，再点击“部署”

3.开刚部署的 Worker，进入“设置 → 域和路由”，点击“添加 → 自定义域”

4.添加四个环境变量:

domain	单域名填 ["example.com"]，保留英文方括号和双引号。   
admin	管理员的完整邮箱地址，例如 root@example.com。   
jwt_secret	用于验证登录凭证。可以用密码管理器生成一串 32 位以上的随机英文字母和数字，避开特殊符号。    
password	管理员登录密码，单独生成并保存，和上面的密钥用不同的值。    

如果有两个域名，domain 的值可以照下面的格式填写。两个域名之间用英文逗号隔开，整个列表只用一对方括号。    
["example.com","example.org"]

5.创建 D1 和 KV，绑定到同一个 Worker  
KV 命名空间	kv	cloudmail   
D1 数据库	db	cloudmail   

6.开启邮件路由，让不同前缀都能收信   
返回 Cloudflare 的域名列表，打开邮箱域名 example.com，进入“电子邮件 → 电子邮件路由（Email Routing）”。    
点击接入域名，按提示检查并添加收信所需的 DNS 记录，完成激活。如果看到已有 MX 记录冲突，先确认原来的邮箱是否还在使用。    
进入“路由规则”，找到 Catch-all（全匹配），点击右侧的三个点，选择“编辑”。   
把操作改成发送到 Worker，目标选第一步部署的 Cloud Mail Worker。保存后，确认这条规则的状态已经开启。   
