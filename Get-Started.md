## 开始之前

本项目基于 Selenium，它的优点在于使用简单方便，您可以像 `jQuery` 那样简单的获取页面的值，我们只对其进行了一些指令扩展，如果需要对于 Selenium 的帮助，请查阅：<http://webdriver.io>

在运行程序之前，你需要先启动 Selenium 的相关驱动，它可以是：<https://github.com/vvo/selenium-standalone> 或者 `java -jar selenium-server-standalone-2.53.1.jar`

## Usage

如 `index.js` 中，首先加载 `const client = require('./core/client');`，之后即可使用扩展指令，如：

```javascript
client.login('username', 'password').getUserInfo().then((result) => console.log(result)).end();
```

其中 `end` 表示命令结束关闭浏览器。