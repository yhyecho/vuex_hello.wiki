> TB_FORMULA 指标模板表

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