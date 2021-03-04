# 1 通电获取配置接口说明：
## 盒子上电后主动调用公网获取盒子配置接口，获取盒子绑定企业的模板、设备编号、emqx topic等数据。
## 请求协议：HTTP
## 请求方式：POST
## 请求头： HTTP/1.1
`Content-Type: application/x-www-form-urlencoded`
## 请求地址：
`http:// ${域名或IP}/service/iots/pBox/deviceConfig `
`https:// ${域名或含IP}/service/iots/pBox/deviceConfig`
## 请求参数： macAddr = ${macAddr}
## 响应体：
`{`
  `"code": 200,`
  `"message": "Success",`
  `"data": "templateUniqueId,clientid,mqttTopic,deviceid,mqttHost,secret"`
`}`
说明：
templateUniqueId: 模板id             
clientid:所属组织层clientid
mqttTopic: emqx topic   
deviceid:绑定的设备编号                                  
mqttHost:EMQ接收地址
secret: 秘钥，暂不可用
 
示例：
POST  https://{addr}/service/iots/pBox/deviceConfig?macAddr=865532043354873
Headers:
Content-Type: application/x-www-form-urlencoded
body:
macAddr=865542342324184873
响应报文：
{
    "code": 200,
    "message": "Success",
    "data": "AA,BB,CC/DD,1234,152.182.169.183:8080,3caa76121n"
}
