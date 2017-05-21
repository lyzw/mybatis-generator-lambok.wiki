## mybatis-generator-lambok
本项目是对mybatis-generator的针对lambok的修改版，修改内容包括如下：
1. 增加对lambok的支持
2. 修改Model类的注释，使用数据库的注释作为Model属性的注释
修改后generatorConfig.xml需要做如下对应的修改
`
<context id="mysqlTables" targetRuntime="MyBatis3">
<!-- 如下语句增加lambok支持 -->
<property name="islambok" value="true"/>
.....
</context>
`