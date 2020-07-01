#### UserAgent接入规则
```
接入凤飞sdk或者凤飞api，移动设备请求接口时UserAgent需要设置为系统浏览器默认UserAgent。

Android例如：Mozilla/5.0 (Linux; Android 10; COL-AL10 Build/HUAWEICOL-AL10; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/74.0.3729.186 Mobile Safari/537.36

iOS例如：Mozilla/5.0 (iPhone; CPU iPhone OS 13_1_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148

PS： app 端所有和广告相关的网络请求都执行此标准。包括：广告请求、报告、点击等所有的网络请求。
```
