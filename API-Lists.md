## Login

用于用户登录，会返回 `seesionid`。

Params:

| Params | Description | Example |
| --- | --- | --- |
| username | (String)登录教务处的用户名  | 201310311010 |
| password | (String)登录教务处的密码 | password |

Return Value:

| Value | Description | Example |
| --- | --- | --- |
| login | (Boolean)是否登录成功 | true |
| session | (String)用于登录的相应 Cookie | fsfsx2133124 |

对Session字段存在疑问: <http://codesky.me/archives/javascript-simulate-login.wind>

***

## CheckLogin

检查用户是否已成功登录，或已有 Cookie 是否失效，如果未失效，会自动进行登录操作。

Params（可不填）:

| Params | Description | Example |
| --- | --- | --- |
| sessionId | (String)用于登录的相应Cookie  | fsfsx2133124 |

Return Value:

| Value | Description | Example |
| --- | --- | --- |
| login | (Boolean)是否登录成功 | true |

***

## GetUserInfo

输出登录用户的基本信息，如果未登录，则不会有相应条目，仅显示 `{login: false}`。

Params: None

Return Value:

| Value | Description | Example |
| --- | --- | --- |
| login | (Boolean)是否已登录 | true |
| name | (String)姓名 | 敖天羽 |
| rank | (String)用户等级 | 学生 |
| bookNoBackNumber | (String)尚未归还的书的数量 | 0 |
| bookBackTime | (String)最近需要还书的时间（不需要为-1）| -1 |
| ecardMoney | (String)一卡通余额 | 27.25 |