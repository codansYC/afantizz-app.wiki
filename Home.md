###  基础配置

1.接口域名
 测试域名: http://testapp.afantizz.com
 正式域名: http://app.afantizz.com

2.接口基本参数
 appVersion(版本号 第一期1.0.0)
 platform(平台:iOS,android)
 timestamp(时间戳)
 requestId(9位整数随机数)
 signature(签名)参数，以做请求合法性的验证

3.请求合法性验证规则(客户端需与后台一致)
  客户端与后台保持同一appkey常量，测试appkey='EqBAYzVRw2k7FswL'，正式的后续给出。
  signature生成规则：将timestamp、requestId、appkey的值按字典升序排序拼成一个字符串。然后对生成的字符串进行SHA1加密，即得到   signature。* 