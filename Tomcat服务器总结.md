
0）组成结构

构成：
1.server代表整个catalina serverlet容器
2.service：由一个或多个connector以及一个共享的engine处理引擎组成
3.connector 在指定端口上监听客户请求，并将请求交给Engine处理（coyote http 和coyoteJK2）
4.Engine 必须配置在Service组件下，Engine可以配置多个虚拟主机。
5.host 代表一个虚拟主机，每个虚拟主机下配置一个或多个web应用，每个web应用对应一个context，有一个context path
6.context 在创建时根据$catalina_home/conf/web.xml 和 $webapp/web-inf/web.xml 载入servlet


1）处理request 的过程。

<0>请求被发送到本机端口8080，被在那里侦听的Coyote HTTP/1.1 Connector获得</0>
<1>Connector把该请求交给它所在的Service的Engine来处理，并等待来自Engine的回应</1>
<2>Engine获得请求localhost/wsota/wsota_index.jsp，匹配它所拥有的所有虚拟主机Host</2>
<3>Engine匹配到名为localhost的Host（即使匹配不到也把请求交给该Host处理，因为该Host被定义为该Engine的默认主机）</3>
<4>localhost Host获得请求/wsota/wsota_index.jsp，匹配它所拥有的所有Context</4>
<5>Host匹配到路径为/wsota的Context（如果匹配不到就把该请求交给路径名为""的Context去处理）</5>
<6>path="/wsota"的Context获得请求/wsota_index.jsp，在它的mapping table中寻找对应的servlet</6>
<7>Context匹配到URL PATTERN为*.jsp的servlet，对应于JspServlet类</7>
<8>构造HttpServletRequest对象和HttpServletResponse对象，作为参数调用JspServlet的doGet或doPost方法</8>
<9>Context把执行完了之后的HttpServletResponse对象返回给Host</9>
<10>Host把HttpServletResponse对象返回给Engine</10>
<11>Engine把HttpServletResponse对象返回给Connector</11>
<12>Connector把HttpServletResponse对象返回给客户browser</12>

2)加载器类型

其中： 
- Bootstrap - 载入JVM自带的类和$JAVA_HOME/jre/lib/ext/*.jar 
- System - 载入$CLASSPATH/*.class 
- Common - 载入$CATALINA_HOME/common/...，它们对TOMCAT和所有的WEB APP都可见 
- Catalina - 载入$CATALINA_HOME/server/...，它们仅对TOMCAT可见，对所有的WEB APP都不可见 
- Shared - 载入$CATALINA_HOME/shared/...，它们仅对所有WEB APP可见，对TOMCAT不可见（也不必见） 
- WebApp - 载入ContextBase?/WEB-INF/...，它们仅对该WEB APP可见 
- 对于WEB APP线程，它的contextClassLoader是WebApp?ClassLoader 
- 对于Tomcat Server线程，它的contextClassLoader是CatalinaClassLoader 

3)SSL配置
* keytool -genkey -alias tomcat -keyalg RSA  
* tomcat/conf/server.xml : <Connector/>
* keystoreFile="C:/.keystore" ,keystorePass="123456"
* https://localhost:8443
