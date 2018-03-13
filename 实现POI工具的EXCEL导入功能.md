### 总起
实现POI工具的EXCEL导入功能，通过配置导出字段等信息的JSON文件，然后调用实现类的方法同时传入数据即可完成导出。


####  具体操作

>配置JSON信息，文件路径config/import/importExcel.json，配置结构：


```json
{
  "purchasePriceUpdate": [
    {
      "name": "uploadId",    <-- name: POJO字段名
      "displayName": "上传ID"  <-- displayName: Excel列名
    },
    {
      "name": "supplierNo",
      "displayName": "供应商编码"
    }
  ], .....
```

使用范例:
```java
	/**
	 * 售价变更批量导入
	 *
	 * @param request
	 * @return
	 */
	@RequestMapping(value = "sellPriceChangeUpload", method = RequestMethod.POST)
	public Response sellPriceChangeUpload(HttpServletRequest request, HttpSession session) {
		.............
		try {
			List<ProdSellPriceUpdateDto> list = ExcelImport.excelImport(request, "sellPriceUpdate", 
                                  ProdSellPriceUpdateDto.class); 
			response = prodSellInfoImportWriteDubboService.prodSellListImport(list, attribute.getUserId());
		} catch (Exception e) {
			log.error("售价变更申请Excel导入失败\n{}", ExceptionUtils.getFullStackTrace(e));
		}
		return response;
	}
```

如需要在导入中记录行号， 需在POJO中添加"LineNum"字段， 如:
```java
@Data
public class ProdSellPriceUpdateDto implements Serializable {

    private static final long serialVersionUID = -3554750664711381812L;

    /**上传ID*/
    private String uploadId;

    .....

    /**行号*/
    private Long lineNum;

}
```

