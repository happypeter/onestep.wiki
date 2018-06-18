# 手机短信相关

逻辑是这样的：client 端输入手机号，把手机号发送给 api 处理，所以 client 端除了显示一个 60秒 的下次发送时间外，不需要添加任何阿里云相关的 sms 服务的信息。


api/config/config.js

```
  accessKeyId: 'LTAI4tD6DeXrcjkA',
  secretAccessKey: '8VX5jBJaHWv6E3kcxmHFoEqyQ3Xdcj',
  queueName: 'xxx',
  TemplateCode: 'SMS_137685825',
  SignName: '好奇猫',
  timeLimit: 10,
```

api 代码中，拿到阿里云那边给的各项信息，`queueName` 一项不用填写。