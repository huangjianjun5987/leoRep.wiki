# 供应商入驻列表

## 接口描述  

供应商入驻列表分页条件查询


## 接口地址

    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: /sc/supplier/querySettledList
    返回数据格式: JSON

___

## 接口参数说明

### 请求参数  

| 字段名称     | 类型    | 是否必须 | 字段描述       |
|:------------|:-------|:--------|:--------------|
| pageNum     | Number | 否      | 当前页，从1开始 |
| pageSize    | Number | 否      | 每页条数       |
| providerNo  | String | 否      | 供应商编号      |
| providerName | String | 否      | 供应商名称      |
| registLicenceNumber | String | 否      | 供应商营业执照号      |
| providerType | Number | 否      | 供应商类型:1:供应商;2:供应商地点      |
| grade | Number | 否      | 供应商等级:1:战略供应商;2:核心供应商;3:可替代供应商.供应商地点级别:1:生产厂家;2:批发商;3:经销商;4:代销商;5:其他      |
| status | Number | 否      | 供应商状态:0:草稿;1:待审核;2:已审核;3:已拒绝;4:修改中     |
| settledDate | Number | 否      | 供应商入驻日期      |

### 请求的示例代码


### 响应结果

| 字段名称     | 类型    | 是否必须 | 字段描述       |
|:------------|:-------|:--------|:--------------|
| id    | String | 否      | 供应商ID       |
| providerNo  | String | 否      | 供应商编号      |
| providerName | String | 否      | 供应商名称      |
| registLicenceNumber | String | 否      | 供应商营业执照号      |
| providerType | Number | 否      | 供应商类型:1:供应商;2:供应商地点      |
| grade | Number | 否      | 供应商等级:1:战略供应商;2:核心供应商;3:可替代供应商.供应商地点级别:1:生产厂家;2:批发商;3:经销商;4:代销商;5:其他      |
| spStatus | Number | 否      | 供应商状态:0:草稿;1:待审核;2:已审核;3:已拒绝;4:修改中，如果是该条数据是供应商地点则是供应商地点对于的供应商状态      |
| status | Number | 否      | 供应商/供应商地点状态:0:草稿;1:待审核;2:已审核;3:已拒绝;4:修改中，如果该条信息是供应商则是供应商状态，如果该条信息是供应商地点则是供应商地点状态      |
| failedReason | String | 否      | 审核失败原因      |
| settledDate | Number | 否      | 供应商入驻日期      |


### 响应的示例代码

```json
{
    "timestamp": 1500446884966,
    "code": 200,
    "message": {},
    "data": {
        "pageNum": 1,
        "pageSize": 10,
        "total": 4,
        "data": [
            {
                "id": "xprov151",
                "providerNo": "100003",
                "providerName": "旺旺食品有限公司",
                "registLicenceNumber": "52352346346456",
                "providerType": 1,
                "grade": 2,
                "status": 0,
                "settledDate": "1436889600000"
            },
            {
                "id": "xprov150",
                "providerNo": "100002",
                "providerName": "深圳市豪利门业实业有限公司",
                "registLicenceNumber": "52352346346456",
                "providerType": 1,
                "grade": 2,
                "status": 0,
                "settledDate": "1436889600000"
            },
            {
                "id": "xprov149",
                "providerNo": "100001",
                "providerName": "统一食品有限公司",
                "registLicenceNumber": "52352346346436",
                "providerType": 1,
                "grade": 1,
                "status": 1,
                "settledDate": "1436889600000"
            }
        ]
    },
    "success": true
}
```


