# 根据采购订单id下载PDF文件
## 接口描述 
根据采购订单id下载PDF文件

## 接口地址
    HTTP请求方式：GET
    HTTP请求头类型：Content-Type:application/json;charset=UTF-8
    URI：/sc/pmPurchaseOrder/exportPdf
___

## 接口参数说明
### 请求参数  
| 字段名称         | 类型      | 是否必须 | 字段描述   |
| :----------- | :------ | :--- | :----- |
| purchaseOrderNo| String| 是    | 采购单号|

### 请求示例代码


/sc/pmPurchaseOrder/exportPdf?purchaseOrderNo=1
### 响应参数

响应PDF文件

### 返回参数


### 响应示例代码


