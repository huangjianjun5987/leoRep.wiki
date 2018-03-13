# 发布流程
## 接口描述 
此接口用于发布工作流zip文件


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: multipart/form-data
    URI: /sc/bpm/newdeploy
    返回数据格式: JSON
___

## 接口参数说明

### 请求参数  
| 字段名称   | 类型      | 是否必须 | 字段描述    |
| :----- | :------ | :--- | :------ |
| fileName| String| 否    | 文件名称(流程名称) |
| file| file| 是    | zip文件|
### 请求示例代码



### 响应参数

| 字段名称      | 类型        | 是否必须 | 字段描述                     |
| :-------- | :-------- | :--- | :----------------------- |
| timestamp | timestamp | 是    | 时间戳                      |
| message   | String    | 是    | 响应信息                     |
| code      | int       | 是    | 响应码                      |
| success   | boolean   | 是    | true(成功的响应),false(失败的响应) |



### 

### 成功响应示例代码

```json
{
    "timestamp": 1510123123133,
    "code": 200,
    "message": "请求成功",
    "exception": null,
    "data":{},
    "success": true
}
```

### 失败响应示例代码

```json
{
    "timestamp":1498544957809,
    "code":500,
    "message":"请求参数有误",
    "data":null,
    "success":false
}
```
