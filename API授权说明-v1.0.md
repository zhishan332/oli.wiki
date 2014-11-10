### 说明
某些接口需要通过授权才能请求，需要授权的接口会在请求地址文档后注明需要鉴权，鉴权方式是通过Header参数Authorization认证。  
非法请求时会返回401。  
AccessToken的生成由服务端统一生成返回调用方使用，生成规则由服务端制定，调用方只需要记录该token。
### 授权过程  
用户登录-->登录成功获得AccessToken--->请求方记录该AccessToken，在需要鉴权的接口使用  
修改密码-->修改成功返回新的AccessToken
### 授权失效过程  
用户登出（或程序控制登出）-->上次获得的AccessToken失效
### 使用方法
在http请求给Header中Authorization变量赋值AccessToken  
Java调用示例：  
`URLConnection con = url.openConnection();    
 con.setRequestProperty("Authorization", "dddxxxddf123213");
`
