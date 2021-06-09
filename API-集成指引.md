## 域名配置相关操作

### 设置/更新域名配置（POST）

  * endpoint: `http://web-task-ip/streamdns`

  * 参数说明

|参数|说明|
|---|----|
|pullDNS|拉流地址，如d2riyp8k1cxxxx.cloudfront.net|
|pushDNS|推流地址，如video-streaming-server-lb-dee7644xxxx.elb.ap-northeast-1.amazonaws.com|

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

  * endpoint: `http://web-task-ip/streamdns`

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

* endpoint: `http://52.192.109.xx/videostreams`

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

* endpoint: `http://52.192.109.48/videostreams`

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

### 频道水印配置（PUT）

* endpoint: `http://52.192.109.xx/videostreams/{stream-uuid}`

* 参数说明

|参数|说明|
|----|-----|
|WaterMarkFontColor| "#cccccc", 水印字体颜色|
|WaterMarkFontSize|14，水印字体大小|
|WaterMarkLeft| 64，水印位置左偏移|
|WaterMarkText| example，水印内容|
|WaterMarkTop| 64，水印位置右偏移|


* PHP样例代码
```PHP
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://52.192.109.48/videostreams/a431ac26-2f11-43ec-b80f-ebae1486e1a8",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "PUT",
  CURLOPT_POSTFIELDS =>"{\n    \"WaterMarkFontColor\": \"#ccccc\",\n    \"WaterMarkFontSize\": 14,\n    \"WaterMarkLeft\": 64,\n    \"WaterMarkText\": \"EU\",\n    \"WaterMarkTop\": 64\n}",
  CURLOPT_HTTPHEADER => array(
    "Content-Type: application/json"
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;

```