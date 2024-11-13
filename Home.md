欢迎来到 Cloudreve-AfdPay 的文档！

在这你能看到所以关于 Cloudreve-AfdPay 的内容。

> [!NOTE]
> 参考 https://docs.cloudreve.org/use/pro/pay 构建
> 
> 源内容由 @essesoul 发部，由 404工作室 进行修改
> 
> 推荐使用 **Python3.11**

# 前置步骤

1. 需要先[注册爱发电](https://afdian.com/)账户
2. 在[开发人员页面](https://afdian.com/dashboard/dev)获取 **user_id**
3. 在[开发人员页面](https://afdian.com/dashboard/dev)底部获取 **API Token**

# 安装

> [!IMPORTANT]
> 请确认在安装前已完成前置步骤的所有要求！！！<br>
> 请确认在安装前已完成前置步骤的所有要求！！！<br>
> 请确认在安装前已完成前置步骤的所有要求！！！<br>
> （重要的事情说三遍）

本项目支持自动安装以及手动安装

* 自动安装：请前往 [Releases](https://github.com/404net/Cloudreve-AfdPay/releases) 下载脚本
* 手动安装：请前往此 [Wiki](https://github.com/404net/Cloudreve-AfdPay/wiki/安装) 进行手动安装

# 配置

在[爱发电开发者页面](https://afdian.com/dashboard/dev)设置 Webhook 地址: `http://example.com:5000/afdian`

将 `example.com` 更换为你的域名或IP并保存

如果没有报错则说明成功

在 Cloudreve 的 `管理后台` → `参数设置` → `增值服务` → `自定义付款渠道` 中填写付款方式名称、支付接口地址以及通信密钥

接口地址为： `http://example.com:5000/order/create`（将 `example.com` 更换为你的域名或IP并保存）

通信密钥可随意填写，暂未加入签名验证