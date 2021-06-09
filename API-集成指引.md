## 获取API URL

* 频道操作相关 http://web-task-ip/videostreams
  * 支持方法 POST、GET

* 域名配置相关 http://web-task-ip/streamdns
  * 支持方法 POST、GET


## 域名配置相关操作

### 设置/更新域名配置（POST）

  * 参数说明

|参数|说明|
|---|----|
|pullDNS|拉流地址，如d2riyp8k1cxxxx.cloudfront.net|
|pushDNS|推流地址，如video-streaming-server-lb-dee76447f5a.elb.ap-northeast-1.amazonaws.com|

  * PHP 样例代码
```PHP
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://52.192.109.xx/streamdns",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS =>"{\n    \"pullDNS\":\"d2riyp8k1cxxxx.cloudfront.net\",\n    \"pushDNS\":\"video-streaming-server-lb-dee76447f5axxxxx.elb.ap-northeast-1.amazonaws.com\"\n}",
  CURLOPT_HTTPHEADER => array(
    "Content-Type: application/json"
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;

```

### 获取域名配置（GET)

  * PHP 样例代码
```PHP
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://52.192.109.xx/streamdns",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

## 频道相关操作

### 获取频道清单（GET）

* PHP样例代码
```PHP
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://52.192.109.xx/videostreams",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;

```

### 创建频道(POST)

* 参数说明

|参数|说明|
|---|----|
| videoname |频道名称|
| description |频道描述|
| isFlv |是否开启FLV输出|
| isHls |是否开启HLS输出|
| isCMAF | 是否开启CMAF输出|
| outdate |频道过期时间，过期之后频道媒体服务器销毁节省成本|

* PHP 样例代码
```PHP
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://52.192.109.48/videostreams",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS =>"{\n    \"description\": \"test2\",\n    \"isFlv\": true,\n    \"isHls\": true,\n    \"outdate\": \"2021/6/18\",\n    \"videoname\": \"test2\"\n}",
  CURLOPT_HTTPHEADER => array(
    "Content-Type: application/json"
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
