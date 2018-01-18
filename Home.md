### 一、基础配置

1、接口域名
 测试域名: http://testapp.afantizz.com
 正式域名: http://app.afantizz.com

2、接口基本参数
 appVersion(版本号 第一期1.0.0)
 platform(平台:iOS,android)
 timestamp(时间戳)
 requestId(9位整数随机数)
 signature(签名)参数，以做请求合法性的验证

3、请求合法性验证规则(客户端需与后台一致)
  客户端与后台保持同一appkey常量，测试appkey='EqBAYzVRw2k7FswL'，正式的后续给出。
  signature生成规则：将timestamp、requestId、appkey的值按字典升序排序拼成一个字符串。然后对生成的字符串进行SHA1加密，即得到    signature

###  二、接口

1、 时间同步接口
 url: /time/timestamp/
 参数：基础参数无需额外参数
 返回数据：{
   "err_code": 0, 
   "err_msg": "success", 
   "data": {
     "timestamp": "1453277900"
   }
 }

2、 获取验证码
 url: /login/captcha
 参数：phone 手机号码
 返回数据：{
   "err_code": 0, 
   "err_msg": "success", 
   "data": {   //测试的时候直接返回data数据
     "captcha": "145327"
   }
  }

3、 用户登录
 url:/login/login
 参数：phone 手机号码
      captcha 验证码
 返回数据：{
      "err_code": 0, 
      "err_msg": "success", 
      "data": {
       "token": "12908fa5a8bce03d35358ca331bb51e2",
       "phone" : "13222222222"
    }
  } 

4、 用户退出登录
 url: /user/logout
 参数: token 用户token
       registration_id 极光注册ID //没有可不传或传0
 返回数据: {
     "err_code": 0, 
     "err_msg": "success", 
     "data": {}
  }  