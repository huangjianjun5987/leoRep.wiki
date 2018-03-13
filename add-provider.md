

# 新增供应商
## 接口描述  
此接口用于新增供应商 


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: /sc/supplier/insertSupplierInfo
    返回数据格式: JSON


## 接口参数说明
### 请求参数  

- supplierBasicInfo的属性字段

| 字段名称        | 类型      | 是否必须 | 字段描述                            |
| :---------- | :------ | :--- | :------------------------------ |
| companyName | String  | 是    | 公司名称                            |
| spNo        | String  | 是    | 供应商编号                           |
| grade       | Integer | 是    | 供应商等级（1:战略供应商;2:核心供应商;3:可替代供应商） |
| settledTime | Date    | 是    | 入驻时间                            |


- supplierOperTaxInfo的属性字段

| 字段名称                        | 类型     | 是否必须 | 字段描述           |
| :-------------------------- | :----- | :--- | :------------- |
| companyLocProvince          | String | 是    | 省份名            |
| companyLocCity              | String | 是    | 城市名            |
| companyLocCounty            | String | 是    | 地区名            |
| companyLocProvinceCode      | String | 是    | 省份code         |
| companyLocCityCode          | String | 是    | 城市code         |
| companyLocCountyCode        | String | 是    | 地区code         |
| companyDetailAddress        | String | 是    | 终止公司详细地址       |
| registrationCertificate     | String | 是    | 商标注册证/受理通知书url |
| regCerExpiringDate          | Date   | 是    | 商标注册证/受理通知书到期日 |
| qualityIdentification       | String | 是    | 食品安全认证url      |
| quaIdeExpiringDate          | Date   | 是    | 食品安全认证到期日      |
| foodBusinessLicense         | String | 是    | 食品经营许可证      |
| businessLicenseExpiringDate          | Date   | 是    | 食品经营许可证到期日期      |
| generalTaxpayerQualifiCerti | String | 是    | 一般纳税人资格证电子版url |

-    supplierBankInfo的属性字段

| 字段名称                | 类型     | 是否必须 | 字段描述          |
| :------------------ | :----- | :--- | :------------ |
| accountName         | String | 是    | 开户名           |
| openBank            | String | 是    | 开户行           |
| bankAccount         | String | 是    | 银行账号          |
| bankAccountLicense  | String | 是    | 银行开户许可证电子版url |
| bankLocProvince     | String | 是    | 省份名           |
| bankLocCity         | String | 是    | 城市名           |
| bankLocCounty       | String | 是    | 地区名           |
| bankLocProvinceCode | String | 是    | 省份code        |
| bankLocCityCode     | String | 是    | 城市code        |
| bankLocCountyCode   | String | 是    | 地区code        |
| invoiceHead         | String | 是    | 供应商发票抬头       |

- supplierlicenseInfo的属性字段

| 字段名称                   | 类型         | 是否必须 | 字段描述            |
| :--------------------- | :--------- | :--- | :-------------- |
| companyName            | String     | 是    | 公司名称            |
| registLicenceNumber    | String     | 是    | 注册号(营业执照号)      |
| legalRepresentative    | String     | 是    | 法定代表人           |
| legalRepreCardNum      | String     | 是    | 法人身份证号          |
| legalRepreCardPic1     | String     | 是    | 法人身份证电子版1       |
| legalRepreCardPic2     | String     | 是    | 法人身份证电子版2       |
| licenseLocProvince     | String     | 是    | 省份名             |
| licenseLocCity         | String     | 是    | 城市名             |
| licenseLocCounty       | String     | 是    | 地区名             |
| licenseLocProvinceCode | String     | 是    | 省份code          |
| licenseLocCityCode     | String     | 是    | 城市code          |
| licenseLocCountyCode   | String     | 是    | 地区code          |
| licenseAddress         | String     | 是    | 营业执照详细地址        |
| establishDate          | date       | 是    | 创建时间            |
| startDate              | date       | 是    | 营业开始日期          |
| endDate                | date       | 是    | 营业结束日期          |
| perpetualManagement    | Integer    | 是    | 永续经营(0:否,1:是)   |
| registeredCapital      | BigDecimal | 是    | 注册资本(单位万元)      |
| businessScope          | String     | 是    | 经营范围            |
| registLicencePic       | String     | 是    | 营业执照副本电子版url    |
| guaranteeMoney         | String     | 否    | 供应商质保金收取金额（保证金） |


- saleRegionInfo的属性字段

| 字段名称 | 类型     | 是否必须 | 字段描述 |
| :--- | :----- | :--- | :--- |
| json | String | 是    | 辐射城市 |


- 其他属性字段

| 字段名称       | 类型      | 是否必须 | 字段描述                 |
| :--------- | :------ | :--- | :------------------- |
| commitType | Integer | 是    | 提交类型 （0：保存草稿， 1：提交 ） |


### 请求的示例代码

```json
//新增供应商
{
    "supplierBasicInfo": {
        "companyName": "深圳市豪利门业实业有限公司",
        "spNo": "100002",
        "grade":2,
        "settledTime":"1436889600"
    },
    "supplierOperTaxInfo": {
        "companyLocProvince": "四川省",
        "companyLocCity": "成都市",
        "companyLocCounty": "武侯区",
        "companyLocProvinceCode": "001",
        "companyLocCityCode": "00101",
        "companyLocCountyCode": "00101001",
        "companyDetailAddress": "四川省成都市青白江区×××路××号1",
        "registrationCertificate": "/image/xsdsf.jpg",
        "regCerExpiringDate":"1815580800",
        "qualityIdentification": "62265523258512856",
        "quaIdeExpiringDate":"1878739200",
        "foodBusinessLicense":"/image/asdfg.jpg",
        "businessLicenseExpiringDate":"1878739200",
        "generalTaxpayerQualifiCerti": "sdg234235",
        "taxpayerCertExpiringDate":"2068041600"
    },
    "supplierBankInfo": {
        "accountName": "深圳市豪利门业实业有限公司",
        "openBank": "农业银行天府五街支行",
        "bankAccount": "62265523258512888",
        "bankAccountLicense": "/image/asdfg.jpg",
        "bankLocProvince": "四川省",
        "bankLocCity": "成都市",
        "bankLocCounty": "武侯区",
        "bankLocCountyCode":"00101003",
        "bankLocCityCode":"00103",
        "bankLocProvinceCode":"0023",
        "invoiceHead":"深圳市豪利门业实业有限公司"
    },
    "supplierlicenseInfo": {
        "companyName": "深圳市豪利门业实业有限公司",
        "registLicenceNumber": "52352346346456",
        "legalRepresentative": "杜延金2",
        "legalRepreCardNum": "32152219750506113231",
        "legalRepreCardPic1": "/image/00101001.jpg",
        "legalRepreCardPic2": "/image/00101001.jpg",
        "licenseLocProvince": "广东省",
        "licenseLocCity": "深圳市",
        "licenseLocCounty": "宝安区",
         "licenseLocProvinceCode": "101",
        "licenseLocCityCode": "10101",
        "licenseLocCountyCode": "10101001",
        "licenseAddress":"广东省深圳市宝安区宝成大道xx号",
        "establishDate": 1495527992727,
        "startDate":1496223381100,
        "endDate":1496223381100,
        "perpetualManagement": 0,
        "registeredCapital": 5001,
        "businessScope": null,
        "registLicencePic": "/image/xx.jpg",
        "guaranteeMoney":6000
    },
    "saleRegionInfo": {
    	"json":"[{"code":"11","regionName":"华北地区","regions": [{"code": "110000", "regionName": "北京", "regionType": "2", "regions": [ { "code": "110100", "regionName": "北京市","regionType": "3" ,"regions":""} ] },{ "code": "120000","regionName": "天津", "regionType": "2", "regions": [ {"code": "120100", "regionName": "天津市","regionType": "3","regions":""}]}]}]"
    },
    "commitType":0
}
```


### 响应参数
| 字段名称      | 类型        | 是否必须 | 字段描述                     |
| :-------- | :-------- | :--- | :----------------------- |
| timestamp | timestamp | 是    | 时间戳                      |
| message   | String    | 是    | 响应中文信息                   |
| code      | int       | 是    | 响应码                      |
| success   | boolean   | 是    | true(成功的响应),false(失败的响应) |

### 返回参数

| 字段名称 | 类型     | 是否必须 | 字段描述    |
| :--- | :----- | :--- | :------ |
| data | String | 是    | 供应商主表ID |






### 响应的示例代码

```json
//正常响应
{
  "timestamp": 1500467934089,
  "code": 200,
  "message": "请求成功",
  "data": "xprov152",
  "success": true
}
```