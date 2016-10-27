Intellj Idea set up the Catalina within ~/.IntelliJIdea2016.2/system/tomcat/

Java Code

* authorization - 注解(认证), 异常，身份认证拦截器，Token管理接口和它的Redis实现，Token的Bean对象
* controller - 登录，注册和用户注册的Controller，以及登录和用户api的Controller
* dao - 帐号, Token, 用户课程和用户到数据库的映射接口
* domain - 用户信息
* mapping - 帐号，Token,　用户课程及用户的映射关系
* model - 帐号，Token,用户和用户课程数据Bean类
* service - 注册，Token和用户服务的接口与实现
* web.util - 常量定义和MD5，响应的JSON工具和HTTP头的UTF8处理

resources

* config.properties
* log4j.properties
* redis.properties
* spring.xml
* spring-mvc.xml
* spring-mybatis.xml

webapp

* js
* static
* WEB-INF
* index.jsp

test - 注册, Token, 用户服务的单元测试