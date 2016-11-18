##How to access
http://*****:9080/SimpleJDBCWeb


##Preparation

###For tWAS configuration

WebSphere administrative console > Resources > JDBC> JDBC providers, create a JDBC provider

WebSphere administrative console > Security > Global Security > Java Authentication and Authorization Service > J2C authentication data, create an alias

WebSphere administrative console > Resources > JDBC> Data Sources, create a DataSource named jms/SimpleDS


###For Liberty configuration

        <feature>jndi-1.0</feature>
        <feature>jsp-2.3</feature>
        <feature>wmqJmsClient-1.1</feature>

    <connectionManager id="myConMgr"/>
    <variable name="wmqJmsClient.rar.location" value="C:/tmp/MQRARv75/wmq/wmq.jmsra.rar"/>
    <jmsQueueConnectionFactory connectionManagerRef="myConMgr" jndiName="jms/SimpleQCF">
    	<properties.wmqJms channel="SYSTEM.DEF.SVRCONN" hostName="*****" queueManager="TESTQM"/>
    </jmsQueueConnectionFactory>
    <jmsQueue jndiName="jms/SimpleQ">
    	<properties.wmqJms baseQueueManagerName="TESTQM" baseQueueName="LQ"/>
    </jmsQueue>


##Expected log output
    [11/17/16 18:13:56:025 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()>
    [11/17/16 18:13:56:056 PST] 000000e8 SystemOut     O 1 record was inserted.
    [11/17/16 18:13:56:056 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()<
    [11/17/16 18:14:01:244 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()>
    [11/17/16 18:14:01:244 PST] 000000e8 SystemOut     O ID: 3. Name: CCC  
    [11/17/16 18:14:01:260 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()<
    [11/17/16 18:14:06:260 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()>
    [11/17/16 18:14:06:260 PST] 000000e8 SystemOut     O 1 record was updated.
    [11/17/16 18:14:06:260 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()<
    [11/17/16 18:14:14:103 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()>
    [11/17/16 18:14:14:103 PST] 000000e8 SystemOut     O ID: 3. Name: BBB  
    [11/17/16 18:14:14:103 PST] 000000e8 SystemOut     O simple.jdbc.SimpleServlet.doGet()<
    [11/17/16 18:14:20:963 PST] 00000083 SystemOut     O simple.jdbc.SimpleServlet.doGet()>
    [11/17/16 18:14:20:963 PST] 00000083 SystemOut     O 1 record was deleted.
    [11/17/16 18:14:20:963 PST] 00000083 SystemOut     O simple.jdbc.SimpleServlet.doGet()<


##What needs to be implemented?
SimpleServlet --- doGet retrieves a message from a queue. doPost putsa message to a queue.

index.jsp --- submit a request to SimpleServlet

web.xml --- resource-ref for QCF and Q

ibm-web-bnd.xml --- specify resource-ref bindings
