`<bean id="exceptionAspect" class="com.itheima10.spring.aop.exception.aspect.ExceptionAspect"></bean>
	
	<aop:config>
		<aop:pointcut expression="execution(* com.itheima10.spring.aop.exception.service.impl.*.*(..))" id="perform"/>
		<aop:aspect ref="exceptionAspect">
			<aop:after-throwing method="throwingMethod" pointcut-ref="perform" throwing="ex"/>
		</aop:aspect>
	</aop:config>`