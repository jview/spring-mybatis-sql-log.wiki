# java接口调用链分析-使用说明

java接口调用链分析，实现从调用开始，可以是从控制层->业务层->dao层及数据库执行的全过程接口调用关系的日志与分析。
功能采用注解+java拦截器+异步线程池的处理机制，以减少对正常业务的影响。同时允许一定的配置性，以便于忽略一些不必要的sql日志，以减少日志量，提高性能。

### 1，系统配置参数spring-context.xml

<!-- 系统配置参数 -->
	<bean id="sysconfigs" class="org.jview.fwork.basedata.util.Sysconfigs">
		<property name="properties">
			<props>
			<!-- sql日志，不记录以下查询类型，以减少日志量，多个可以“,”隔开 -->  
                <prop key="sql.logSqlIgnore">select_seq,select_count</prop>
                <!-- sql日志 ，不记录以下sql中含有此关键字的查询，多个可换行处理 --> 
                <prop key="sql.ignoreKey">
                	FROM tf_sysconfig WHERE ( IF_dEL = 0 and STATUS = 1 )
                </prop>
                <!-- sql日志，不记录以下mapperId的sql，以减少日志量，多个类可按行处理，单个类多个方法，可在后面以","隔开 -->
                <prop key="sql.ignoreSqlId">
                	ModelMapper:selectByExample
                	LogDbMapper:insert,log
                </prop>
                <!-- info,warn级别的sql日志，sql接口执行时间>=以下配置的值才日志（单位ms),如果需要可以把值设大一些以减少日志 量 -->
                <prop key="sql.logInfo">0</prop>
                <prop key="sql.logWarn">2000</prop>
            </props>
         </property>
	</bean>
 
### 2，代码注解LogService

`
	@LogService(title="logMsg.findPageByLogMsg", author="cjh", calls="LogMsgMapper.selectByExample", descs=LogService.noDatas)

	public PageVO<LogMsgPO> findPageByLogMsg(LogMsgPO logMsg, PageVO<LogMsgPO> page) {

		logger.info("----findPageByLogMsg--");

...
}
`

### 3，单元测试效果
![单元测试效果](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/1.png)

### 4，操作日志查看v_log_db
1)查询结果
![查询结果](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/2.png)

2)调用关系
![调用关系](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/3.png)

3)详细信息

![](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/4.png)

![](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/5.png)

### 5，将日志的json_ret中的sql拿去执行。
![](https://github.com/jview/spring-mybatis-sql-log/blob/master/src/docs/pics/6.png)



