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

> TB_APP_TEMP_JQ (郊区部门审核指标模板详情)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|FORMULA_YEAR|VARCHAR2(128)|年份|
|ORG_ID_JQ|VARCHAR2(128)|郊区部门id|
|FORMULA_ID|VARCHAR2(128)|审核指标id|
|COLUMN_NUM|NUMBER(*)|序号|
|ORG_NUMBER|VARCHAR2(128)|机构编号|
|COLUMN_CNAME|VARCHAR2(256)|指标中文名称|
|ORG_NAME|VARCHAR2(128)|机构中文名称|

> TB_APP_TEMP_SQ (市区部门审核指标模板详情)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|FORMULA_YEAR|VARCHAR2(128)|年份|
|ORG_ID_SQ|VARCHAR2(128)|市区部门id|
|FORMULA_ID|VARCHAR2(128)|指标id|
|COLUMN_NUM|NUMBER(*)|序号|
|ORG_NUMBER|VARCHAR2(128)|机构编号|
|COLUMN_CNAME|VARCHAR2(256)|指标中文名称|
|ORG_NAME|VARCHAR2(128)|机构中文名称|


> TB_APP_MES_JQ (郊区部门退回信息)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORG_ID_JD|VARCHAR2(256)|街道id|
|ORG_ID_JQ|VARCHAR2(256)|郊区部门id|
|ORG_NUMBER_JQ|VARCHAR2(256)|郊区部门代号|
|MES_YEAR|VARCHAR2(256)|年份|
|MES_TITLE|VARCHAR2(1024)|退回原因|

> TB_APP_MES_SQ (市区部门退回信息)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORG_ID_JQ|VARCHAR2(256)|郊区部门id|
|ORG_ID_SQ|VARCHAR2(256)|市区部门id|
|ORG_NUMBER_SQ|VARCHAR2(256)|市区部门代号|
|MES_YEAR|VARCHAR2(256)|年份|
|MES_TITLE|VARCHAR2(1024)|退回原因|


> TB_BASESYS (基础信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|YEAR|VARCHAR2(128)|年份|
|BZZF|VARCHAR2(128)|比重增幅|
|ORG_DH|VARCHAR2(128)|机构代号|

> TB_TASK_INFO (报送任务表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|TASK_YEAR|VARCHAR2(128)|年度|
|TASK_END_TIME|VARCHAR2(128)|截止日期|
|TASK_TEXT|VARCHAR2(1280)|报送要求|
|TASK_PATH|VARCHAR2(128)|考核指标路径(向后兼容上传,目前是预制的)|
|TASK_TYPE|VARCHAR2(8)|0保存,1启动|
|TASK_INFO_ID|VARCHAR2(128)|主键|


> TB_USER_INFO (用户信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|LOGIN_ID|VARCHAR2(128)|登陆名|
|LOGIN_PWD|VARCHAR2(128)|密码|
|USER_NAME|VARCHAR2(128)|姓名|
|USER_SEX|VARCHAR2(8)|性别|
|USER_ADDRESS|VARCHAR2(128)|地址|
|USER_EMAIL|VARCHAR2(128)|邮箱|
|ORG_ID|VARCHAR2(128)|单位id|
|USER_CARD|VARCHAR2(128)|身份证号|
|REG_TIME|VARCHAR2(128)|注册时间|
|USER_EMS|VARCHAR2(128)|邮编|
|USER_ZW|VARCHAR2(128)|职务|
|USER_AGE|VARCHAR2(128)|年龄|
|USER_PHO|VARCHAR2(128)|手机号|

> TB_USER_ROLE (用户角色表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ORLEUSER_ID|VARCHAR2(128)|主键|
|LOGIN_ID|VARCHAR2(128)|用户id|
|ROLE_ID|VARCHAR2(128)|角色id|

> TB_ROLE_INFO (角色信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ROLE_ID|VARCHAR2(128)|角色id|
|ROLE_NAME|VARCHAR2(128)|角色名|
|ROLE_ORDER|VARCHAR2(128)|排序|
|ROLE_TEXT|VARCHAR2(1024)|描述|

> TB_ROLE_MENU (角色菜单表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|ROLEMENU_ID|VARCHAR2(128)|主键|
|ROLE_ID|VARCHAR2(128)|角色|
|MENU_ID|VARCHAR2(128)|菜单|

> TB_MENU_INFO (菜单信息表)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|MENU_ID|VARCHAR2(128)|菜单id|
|MENU_NAME|VARCHAR2(128)|菜单名|
|MENU_URL|VARCHAR2(128)|菜单url|
|MENU_LV|VARCHAR2(128)|菜单级别|
|MENU_ORDER|VARCHAR2(128)|排序|
|PAR_ID|VARCHAR2(128)|父节点id,顶级节点就是99|


> TB_LOG_INFO (日志信息)

|字段名称|字段类型|说明|
|:--:|:--:|:--|
|LOG_ID|VARCHAR2(128)|日志id|
|LOG_INFO|VARCHAR2(2048)|日志内容|
|LOGIN_ID|VARCHAR2(128)|操作人id|
|PUT_TIME|VARCHAR2(128)|操作时间|
|USER_NAME|VARCHAR2(128)|用户名|
