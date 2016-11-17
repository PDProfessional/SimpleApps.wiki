##How to access
http://*****:9080/SimpleJMSWeb

![clipboard02](https://cloud.githubusercontent.com/assets/22172472/20396812/d6cd495c-ad2a-11e6-9bb4-26ed1a3e2bf5.jpg)

##Preparation

###For tWAS configuration

WebSphere administrative console > Resources > JMS > Queue connection factories, create jms/SimpleQCF

WebSphere administrative console > Resources > JMS > Queue, create jms/SimpleQ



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
    [11/17/16 1:56:54:207 PST] 000000fd SystemOut     O simple.jms.SimpleServlet.doPost()>
    [11/17/16 1:56:54:239 PST] 000000fd SystemOut     O put message: Hello SimpleJMS
    [11/17/16 1:56:54:254 PST] 000000fd SystemOut     O simple.jms.SimpleServlet.doPost()<
    [11/17/16 1:56:58:004 PST] 000000fd SystemOut     O simple.jms.SimpleServlet.doGet()>
    [11/17/16 1:56:58:020 PST] 000000fd SystemOut     O get message: Hello SimpleJMS
    [11/17/16 1:56:58:020 PST] 000000fd SystemOut     O simple.jms.SimpleServlet.doGet()<


##What needs to be implemented?
SimpleServlet --- doGet retrieves a message from a queue. doPost putsa message to a queue.

index.jsp --- submit a request to SimpleServlet

web.xml --- resource-ref for QCF and Q

ibm-web-bnd.xml --- specify resource-ref bindings
