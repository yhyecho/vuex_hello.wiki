> TB_FORMULA (指标模板表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|FORMULA_ID|VARCHAR2(256)|指标id(版本号+单元格位置 如201612J9)|
|VERSION|NUMBER(*)|版本号(年月就是版本号:yyyyMM),月份默认为12[例子 201612]|
|FORMULA_PLACE|VARCHAR2(256)|单元格位置(如J9)|
|COLUMN_CNAME|VARCHAR2(256)|对应单元格中文名称(如J9的 中文组合名称为:城乡居民可支配收入增长率-当年城乡居民可支配收入-部门),备注不要开头的代号和结尾的(分数/单位)|
|COLUMN_NUM|NUMBER(*)|该列的序号(数值型)|
|FORMULA_TYPE|NVARCHAR2(16)|G代表通用,A代表a类,B代表B类,C带表C类指标|
|USED_IS|NUMBER(*)|是否需要填写,0需要,1不需要|
|FORMULA_UNIT|NVARCHAR2(16)|单位|
|ISNUMBER|VARCHAR2(2)|是否为数值类型[0]是[1]否|

> TB_FORMULA_APP (指标与流程映射表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|YEAR|VARCHAR2(128)|年份|
|XZ_ORG_ID|VARCHAR2(128)|街道ID|
|APP_JQTYPE|VARCHAR2(128)|郊区审核环节数组[],都审核完=0|
|APP_SQTYPE|VARCHAR2(128)|市区审核环节数组[],都审核完=0|
|ORG_TYPE|VARCHAR2(128)|街道类型A,B,C|
|APP_ALTYPE|VARCHAR2(128)|0未发布,1已发布|
|APP_JQINFO|VARCHAR2(128)|郊区审核流程|
|APP_SQINFO|VARCHAR2(128)|市区审核流程|
|SB_TYPE|VARCHAR2(128)|郊区农工委是否上报,1已经上报|

> TB_FORMULA_TIT (指标标题信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|FORMULA_YEAR|VARCHAR2(128)|年份|
|FORMULA_ID|VARCHAR2(128)|指标id|
|FORMULA_TITLE|VARCHAR2(128)|指标标题|
|FORMULA_TYPE|VARCHAR2(128)|指标类型G,A,B,C|
|COLUMN_NUM|NUMBER(*)|指标序号|

> TB_FORMULA_VA (街道指标表A(存放街道和郊区与市区的数据))

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|VALUES_ID|VARCHAR2(256)|指标id_年份_街道id_值的单元格位置|
|VALUE_YEAR|VARCHAR2(256)|年份|
|ORG_ID|VARCHAR2(256)|街道ID|
|FORMULA_ID|VARCHAR2(256)|指标表指标ID|
|FORMULA_PLACE|VARCHAR2(256)|指标的单元格位置(如J9)|
|VALUE_A|VARCHAR2(256)|街道上报值|
|VALUE_B|VARCHAR2(256)|郊区审核值|
|VALUE_C|VARCHAR2(256)|市区审核值|
|USED_IS|NUMBER(*)|是否需要填写,0需要,1不需要|
|OR_NUM|NUMBER(*)|街道序号|
|COL_NUM|NVARCHAR2(16)|列标识(A,B,C)代表第几列|
|ROW_NUM|NUMBER(*)|行标识(如1,2,3,4,5....) 代表第几行|
|VLUE_PLACE|VARCHAR2(256)|值的单元格位置(如J10)|

> TB_ORG_INFO (机构信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORG_ID|VARCHAR2(128)|机构id(主键,序列)|
|ORG_NUMBER|VARCHAR2(128)|机构编号|
|ORG_NAME|VARCHAR2(128)|机构名)|
|ORG_LV|VARCHAR2(128)|机构级别|
|ORG_ORDER|VARCHAR2(128)|排序字段|
|PUT_TIME|VARCHAR2(128)|录入时间|
|PUT_USER_ID|VARCHAR2(128)|录入人|
|ORG_JC|VARCHAR2(128)|机构简称|
|ORG_PARID|VARCHAR2(128)|上级单位id|
|ORG_XZ|VARCHAR2(8)|机构性质,0大区,1街道,2郊区部门,3市区部门,4郊区农工委,5市区农工委,99顶级街道|
|ORG_FL|VARCHAR2(8)|分类:A现代农业主导型,B先进制造业主导型,C现代服务业主导型|
|ORG_NY|VARCHAR2(8)|1:涉农街道,2:非涉农街道|
|ORG_LYX|VARCHAR2(8)|1:旅游型,2:特色专业市场型|

> TB_APP_INFO (审核流程模板表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORG_TYPE|VARCHAR2(128)|街道类型:A,B,C|
|APP_JQTYPE|VARCHAR2(1280)|郊区审核数组|
|APP_SQTYPE|VARCHAR2(1280)|市区审核数组|

> TB_APP_INFO (审核流程模板表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORG_TYPE|VARCHAR2(128)|街道类型:A,B,C|
|APP_JQTYPE|VARCHAR2(1280)|郊区审核数组|
|APP_SQTYPE|VARCHAR2(1280)|市区审核数组|
