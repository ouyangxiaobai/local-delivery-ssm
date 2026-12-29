# 同城配送与商家信息系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52201) · [GitHub](https://github.com/ouyangxiaobai/local-delivery-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/local-delivery-ssm)

平台按商家组织商品和配送信息，前台提供列表、详情与留言，管理端集中处理商家资料和配送记录。可从 ShangjiaxinxiController、PeisongxinxiController 阅读相应逻辑。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 前台商品展示

![前台商品展示](docs/1.png)

### 商品详情

![商品详情](docs/2.png)

### 前台信息填写

![前台信息填写](docs/3.png)

### 后台登录

![后台登录](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 15 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE ssmtcpsxthsg7676x1b4 CHARACTER SET utf8mb4;
USE ssmtcpsxthsg7676x1b4;
SOURCE schema.sql;
~~~

## 部署应用

将 src 设为源码目录，WebRoot 作为站点根目录。编辑 [Spring 数据源](src/applicationContext.xml)，另为 [JDBC 工具](src/com/util/db.java) 设置 DB_USERNAME 和 DB_PASSWORD。部署至 Tomcat 8.5，入口为 index.jsp。支付示例未收录。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/hsg7676X1B4`，访问 `http://localhost:8080/hsg7676X1B4/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

新建虚构商户与商品，检查前台详情。用模拟地点登记配送记录并检查状态，避免提交真实住址、电话或支付信息。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
antlr-2.7.6.jar
aopalliance-1.0.jar
asm-3.3.1.jar
aspectjweaver-1.6.9.jar
c3p0-0.9.1.2.jar
cglib-2.2.2.jar
cglib-nodep-2.2.jar
classworlds-1.1.jar
commons-beanutils-1.7.0.jar
commons-beanutils.jar
commons-chain-1.2.jar
commons-collections-3.2.1.jar
commons-dbcp-1.4.jar
commons-digester-2.0.jar
commons-fileupload-1.2.1.jar
commons-httpclient-3.1.jar
commons-io.jar
commons-lang-2.5.jar
commons-logging-1.1.1.jar
commons-logging-api-1.1.jar
commons-pool-1.5.3.jar
commons-validator-1.3.1.jar
dom4j-1.6.1.jar
dwr.jar
ehcache-1.2.3.jar
ejb3-persistence.jar
ezmorph-1.0.5.jar
javassist-3.17.1-GA.jar
javax.servlet.jsp.jstl.jar
jcommon-1.0.12.jar
jotm.jar
jsf-api.jar
jsf-impl.jar
json-lib-2.2-jdk15.jar
json_simple-1.1.jar
jsp-api.jar
jspsmartupload.jar
jstl-1.2.jar
jstl-impl.jar
jta-1.1.jar
jtds1.2.jar
jxl.jar
log4j-1.2.17.jar
mybatis-3.2.2.jar
mybatis-spring-1.2.2.jar
mysql-connector-java-5.1.34.jar
org.springframework.aop-3.1.1.RELEASE.jar
org.springframework.asm-3.1.1.RELEASE.jar
org.springframework.aspects-3.1.1.RELEASE.jar
org.springframework.beans-3.1.1.RELEASE.jar
org.springframework.context-3.1.1.RELEASE.jar
org.springframework.context.support-3.1.1.RELEASE.jar
org.springframework.core-3.1.1.RELEASE.jar
org.springframework.expression-3.1.1.RELEASE.jar
org.springframework.instrument-3.1.1.RELEASE.jar
org.springframework.instrument.tomcat-3.1.1.RELEASE.jar
org.springframework.jdbc-3.1.1.RELEASE.jar
org.springframework.jms-3.1.1.RELEASE.jar
org.springframework.orm-3.1.1.RELEASE.jar
org.springframework.oxm-3.1.1.RELEASE.jar
org.springframework.transaction-3.1.1.RELEASE.jar
org.springframework.web-3.1.1.RELEASE.jar
org.springframework.web.portlet-3.1.1.RELEASE.jar
org.springframework.web.servlet-3.1.1.RELEASE.jar
org.springframework.web.struts-3.1.1.RELEASE.jar
spring-beans-2.5.6.jar
spring-context-2.5.6.jar
spring-core-2.5.6.jar
spring-web-2.5.6.jar
struts2-convention-plugin-2.1.8.1.jar
struts2-core-2.1.8.1.jar
struts2-embeddedjsp-plugin-2.1.8.1.jar
struts2-jfreechart-plugin-2.1.8.1.jar
struts2-json-plugin-2.1.8.1.jar
struts2-spring-plugin-2.1.8.1.jar
xapool.jar
xwork-core-2.1.6.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
