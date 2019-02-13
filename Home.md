# 动态监测子系统后端接口文档
    所有接口请求方式都为post请求
    传输方式为JSON数据格式
    所有Excel文件生成的文件名都为UTF-8编码后字符串, 前端使用文件名需进行解码转换
### 通用传输对象
    所有参数都会作为一个通用对象返回,格式为:
    {
     msg:"简略信息",
     status:"状态码",
     data:[数据]
    }
    状态码表示涵义如下
    成功      SUCCESS(0,"SUCCESS") 
    失败      ERROR(1,"ERROR") 
    需要登录  NEED_LOGIN(10, "NEED_LOGIN")
    参数错误  ILLEGAL_ARGUMENT(2, "ILLEGAL_ARGUMENT") 
### 接口简略信息如下

### [任务报送接口](https://github.com/Initail/dynamic/wiki/%E4%BB%BB%E5%8A%A1%E6%8A%A5%E9%80%81%E6%8E%A5%E5%8F%A3) 
* /dynamic/dataFileUploadQuery/list  
* /dynamic/dataFileUploadQuery/exportExcel  
* /dynamic/dataFileUploadQuery/listJobDateDetail  
* /dynamic/dataFileUploadQuery/exportExcelDetail  
* /dynamic/dataFileUploadQuery/openReploadServer  
* /dynamic/dataFileUploadQuery/selectJobListSituation  
* /dynamic/dataFileUploadQuery/selectJobListByDay  

 ### [异常数据分析接口](https://github.com/Initail/dynamic/wiki/%E5%BC%82%E5%B8%B8%E6%95%B0%E6%8D%AE%E5%88%86%E6%9E%90%E6%8E%A5%E5%8F%A3)
* /dynamic/abnormalDataAnalysis/list

### [报送数据汇总接口](https://github.com/Initail/dynamic/wiki/报送数据汇总接口)
* /dynamic/dataStatistics/list
* /dynamic/dataStatistics/listByTime
* /dynamic/dataStatistics/exportExcel
* /dynamic/dataStatistics/exportExcelByTime
* /dynamic/dataStatistics/listOrExport
* /dynamic/dataStatistics/listOrExport2
### [报送服务操作接口](https://github.com/Initail/dynamic/wiki/报送服务操作接口)
* /dynamic/serverMonitor/list
* /dynamic/serverMonitor/setServerStatus
* /dynamic/serverLog/list

### [收费站字典查询接口](https://github.com/Initail/dynamic/wiki/收费站字典查询接口)
* /dynamic/dictStationS/getManagerList
* /dynamic/dictStationS/getRoadListByManagerId
* /dynamic/dictStationS/getStationListByRoadId

### [数据详情查询接口](https://github.com/Initail/dynamic/wiki/数据详情查询接口)
* /dynamic/errorReportData/list
* /dynamic/errorReportData/exportExcel
* /dynamic/ReportData/list
* /dynamic/ReportData/exportExcel

### [旬报接口](https://github.com/Initail/dynamic/wiki/旬报接口)
* /dynamic/dataReport/list
* /dynamic/dataReport/export
