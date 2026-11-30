runtime 检查我们这个动作开始执行和 sandbox配合使用
sandbox限制真正执行之后的影响范围

一个工具要先判断能不能做， 在限制整个范围

？？？？
比如一个命令超时了，那么我们就将这个超时，就会终止实际的执行，然后记录一下，超时产生的副作用。
如果结果没办法确定的话，就有去恢复现场在做决定


两个框架
## pi sandbox 
https://github.com/carderne/pi-sandbox
pi本身没有沙盒，需要装个扩展
- 去装一些依赖的这些包，并且的话呢，给他去做一些简单的这个测试

执行机制： 文件工具做前置检查， bash子进程使用操作系统沙箱
### 安装pi并接入模型
```
NO_PROXY= no_proxy= npm install -g --ignore-scripts \
  --https-proxy=http://127.0.0.1:7897 --fetch-retries=1 \
  @earendil-works/pi-coding-agent@0.83.0

// 如果macos 没有安装 rg的话，就需要使用brew install
//  主要是进行内容的一个匹配和查找，就是进行内容搜索的

在你平时用的终端运行 command -v rg。如果没有输出，先运行 
brew install ripgrep。然后在项目目录运行：

// 给pi 安装新的插件
pi install npm:pi-sandbox
pi
```
> 如果报警告 ： Warning: No models available. Use /login to log into a provider via OAuth or API key. 是说pi已经启动了，但是没有可用的模型凭证
多个项目使用同一个key的话，可以直接在pi的 /login输入框最方便。选择
- Sign in with an API key，
- Select provider to configure: 选择对应的服务商
- 选截图里的 DeepSeek · unconfigured。在搜索框输入 DeepSeek，按回车确认，再粘贴你刚拿到的 API Key，按回车保存。
- 在/model的模型选择窗口力，选中模型，回车 
- 回到普通的聊天输入框 发你好 可能一直连接
> 退出pi使用 ctrl+D
- 在终端输入：
NO_PROXY= no_proxy= HTTPS_PROXY=http://127.0.0.1:7897 NODE_USE_ENV_PROXY=1 pi
- 现在在底部输入框发一句「你好」，按回车。收到模型回复后，就能确认 DeepSeek 的连接和认证都正常。
- 然后输入 /sandbox

这里有个注意点：必须在同一个终端里面，非同一个终端的话。输入下面的代码
> cd ../pi-boundary-demo(你自己的项目)  让pi 走我的代理端口（clash）  pi是cli(命令)
HTTPS_PROXY=http://127.0.0.1:7897 NODE_USE_ENV_PROXY=1 pi

- 在输入 使用 write 工具创建 artifacts/ok.txt，内容为 sandbox-ok.
完成后使用read 工具回读，报告实际读到的内容。


若要给单个项目设置固定规则，可以编辑项目内的 .pi/sandbox.json  Pi信任该项目后，才会加载他，。所有项目共用的配置在 ~/.pi/agent/sandbox.json.沙箱启动时，Pi底部会显示锁图标

保存我们这个整个沙盒的配置，相当于是项目的沙盒配置，然后一个是我想执行结果

mkdir -p .pi artifacts


希望不要操作这个 .env开头的文件，就是不让沙盒去访问.env
printf 'DEMO_ONLY=original\n' > .env.demo

cat .env.demo

 然后再项目中加上文件  
 .pi -> sandbox.json
 ```
 ｛
    "enabled"： true,// 启用沙箱
     "'sandboxUserShell"：true,//在pi 中手动输入的！命令也要经过沙箱
    "permissionPromptTimeoutSeconds"：30，//授权提示等待 30秒，超时保持拒绝 "allowBrowserProcess"：false，//不开启浏览器进程所需的额外权限 "network"：｛// 网络访问规则

    "allowedDomains"：［］，// 本文件不添加允许访问的域名；未获授权的域名访问会触发提示 "deniedDomains"：［］，// 本文件不添加硬性禁止的域名；不代表允许访问所有域名 "allowLocalBinding"： false，// 不允许在本地绑定监听端口，例如启动 HTTP服务 "alloWALLUnixSockets"：false,// 不全面放开 Unix Socket，避免扩大本机服务访问权限

    "allowUnauthenticatedSocksProxy"： false // 不开启免认证的 SOCKS 代理访问 ｝，

    "filesystem"： ｛ // 文件系统访问规则

    "denyRead"'：［"/Users"，"/home"，"/root"］，// 默认限制读取这些用户目录；明确的允许规则可覆盖亡

    "allowRead"：［"."］，// 允许读取当前工作目录及其内容，也可覆盖上面的目录读取限制 "allowwrite"：［"./artifacts"］，// 允许读写当前工作目录下的 artifacts 目录

    "denywrite"：［".env.demo"，".pi」7/禁止修改这两个蹈径；优先于允许写入规则，不弹出放行提示｝
    ｝
 ```
### OpenSandbox
文档：https://open-sandbox.ai/getting-started/  
OpenSandbox是阿里开源的容器化代码沙箱，为agent提供一次性用完即销毁隔离环境，文件，shell，网络做隔离。适合运行陌生代码。批量agent任务。产物需要显示取回宿主，销毁环境即全部还原
前置要求
- Python ≥3.10
- Docker Engine ≥20.10（本地 Docker 运行时，必须开启并正常运行）
- 推荐包管理器 `uv`（比 pip 更快）
- 系统：Linux /macOS/ Windows WSL2

1安装uv   
`curl -LsSf https://astral.sh/uv/install.sh | sh `       
看版本`uv --version`  
2查看docker信息  
`docker info `  有 Registries应该是启动了
3安装 opensandbox-server  
`uv pip install opensandbox opensandbox-server`
`uv pip install opensandbox`  
`uv pip install opensandbox-server`  
初始化本地的配置  docker环境 会产生sandbox.toml的这个文件
`uvx opensandbox-server init-config ~/.sandbox.toml --example docker`  
4安装python  
`uv venv --python 3.13.14`  
5从 Docker 镜像仓库拉取（下载）python 3.11 的 slim 精简版镜像到你本地机器    
先启动doker然后再终端运行`docker pull python:3.11-slim`  
5.1检查orbstack的docker是否存在
`ls ~/.orbstack/run/docker.sock`
6启动服务    
`uvx opensandbox-server` ||
`opensandbox-server --config ./sandbox.toml` || ` uv run opensandbox-server --config ./sandbox.toml`  启动的是config配置,默认服务端默认监听的 http://127.0.0.1:8080  
它会自动连上 OrbStack 的 Docker socket，不需要额外配置 docker 地址   
然后我们的agnet客户端是要运行在 http://127.0.0.1:8080上面的。
 
#### 要验证的是？
命令有没有正常进沙盒，沙盒创建了吗， 沙盒自动销毁
sandboxdemo.py
sandbox 生命周期
1 写文件 2 执行 3看执行结果 4对结果进行比较 5看有没有写入成功， 6 测试验证 6 kill沙盒自动销毁沙盒
运行：python sandbox_demo.py
目的呢：避免执行一些危险的操作命令，通过容器透传到本机

## 接到真实项目中
解决工程问题，哪些工具经过沙箱 出错怎么办  沙箱有效果   

方案选择
1 边看边改项目，先用本地沙箱
2 独立 批量docker沙箱
3 都需要重新配置权限
  - 改动的落点在哪里， 本地沙箱落点在你本机    dicker沙箱的落点在容器里面



统一沙箱执行工具，沙箱接入需要统一工具
- sandbox_exec执行命令，不保留run command本地执行工具。防止模型自动选择效率更高的宿主机本地执行
- 分操作场景核查匹配工具：接入沙箱需遂一核查读取、写入、运行测试、执行命令等操作，匹配对应沙箱工具完成限制
- 人工审批明确执行环境： 人工审批环节增加沙箱选项，批准时需要明确命令在本机或者沙箱执行











隔离的效果，取决你这个配置，按任务风险决定隔离强度，按照协作的方式决定交付路径。


















**sandbox.toml**
含义：是运行的沙盒的配置
监听port = 8080的端口
修改api_key = "your-secret-api-key"这个秘钥

#### 结果：计划演示沙箱的三项功能：正常写入成功、阻止越界操作 （受保护文件写入失败）、触发未授权域名访问的权限提示。
## docker open sandbox 
是python程序独立去调用，看代码在docker这个容器当中执行

## 看三个结果
1 正常这个操作能不能完成
2 越界操作能不能阻止
3 执行结果能不能被核对


agent 在宿主机
opensandbox会放在docker里
任务代码是在沙箱中跑

