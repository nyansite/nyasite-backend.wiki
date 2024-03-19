# api/user_status

获取已登录用户自身的信息，同时刷新cookie(被废狗删了)

返回：

| Key    | Explain    |
| ------ | ---------- |
| name   | 用户名称       |
| userid | 用户id       |
| mail   | 用户邮箱       |
| level  | 用户等级（详见等级） |
| avatar | 用户头像链接     |

# api/user_status/:id

根据id获取其他用户信息


返回：

| Key    | Explain |
| ------ | ------- |
| name   | 用户名称    |
| level  | 用户等级    |
| avatar | 用户头像链接  |

# api/register

注册;传入表单

提交：

| Key      | Explain |
| -------- | ------- |
| username | 用户名     |
| passwd   | 密码      |
| email    | 电子邮件地址  |

# api/login

登录;传入表单

提交：

| Key      | Explain |
| -------- | ------- |
| username | 用户名或者邮箱 |
| passwd   | 密码      |

