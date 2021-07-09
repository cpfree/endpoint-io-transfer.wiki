# endpoint-io-transfer

终端io传输工具, 方便远程终端设备的输入输出

- 输入: 先将文件转换为Base64编码,再通过文本打印功能将Base64编码输入至远程, 在远程再将Base64编码转换为文件
- 输出: 远程通过 remote-tool 将数据 转化为 bdmp 图片在屏幕上进行显示, 之后本地 endpoint-io-transfer 程序通过识别屏幕显示的图片, 将图片还原成文件.

> bdmp 图片详细请查看
> - <https://github.com/cosycode/bit-data-map>
> - <https://gitee.com/cosycode/bit-data-map>

## 功能介绍

1. 文本打印功能(见项目wiki)
2. 主屏幕试试扫描,并解析bdmp图片为文件
3. 远程生成图片并自动播放幻灯片

   将远程文件夹里面的文件转换成bdmp图片, 并循环播放幻灯片.
   > 生成方式请参考下面的 [remote-tool命令](#remote-tool.jar)

## 环境准备

1. 该程序是使用Java1.8编写的jar程序, 请在本机和远程均安装并配置好JRE1.8运行环境.
2. 本地 获取 endpoint-io-transfer 执行程序.
3. 将 remote-tool 传输至远程终端.
   > 如果可以直接往往远程拷贝文件的话, 则就按你的方式拷贝文件, 然后就可以跳过此步骤!
   > 如果没有上传渠道, 可以使用 endpoint-io-transfer 的 **文本打印功能** 上传文件
   > (remote-tool.jar文件大概只有40Kb, 4到5分钟应该就可以传完了).

### remote-tool.jar
