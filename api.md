# user_status

获取已登录用户自身的信息，同时刷新cookie(被废狗删了)

返回：

| Key    | Explain    |
| ------ | ---------- |
| name   | 用户名称       |
| userid | 用户id       |
| mail   | 用户邮箱       |
| level  | 用户等级（详见等级） |
| avatar | 用户头像链接     |

# user_status/:id

根据id获取其他用户信息


返回：

| Key    | Explain |
| ------ | ------- |
| name   | 用户名称    |
| level  | 用户等级    |
| avatar | 用户头像链接  |