##How to access?
http://*****:9080/SimpleJMSWeb

##Preparation
###For tWAS configuration


###For Liberty configuration
--------------------
<server description="new server">

    <!-- Enable features -->
    <featureManager>
        <feature>jndi-1.0</feature>
        <feature>jsp-2.3</feature>
        <feature>localConnector-1.0</feature>
        <feature>wmqJmsClient-1.1</feature>
    </featureManager>
    
    <!-- To access this server from a remote client add a host attribute to the following element, e.g. host="*" -->
    <httpEndpoint host="*" httpPort="9080" httpsPort="9443" id="defaultHttpEndpoint"/>
                  
    <!-- Automatically expand WAR files and EAR files -->
    <applicationManager autoExpand="true"/>

    <connectionManager id="myConMgr"/>
    <variable name="wmqJmsClient.rar.location" value="C:/tmp/MQRARv75/wmq/wmq.jmsra.rar"/>
    <jmsQueueConnectionFactory connectionManagerRef="myConMgr" jndiName="jms/SimpleQCF">
    	<properties.wmqJms channel="SYSTEM.DEF.SVRCONN" hostName="*****" queueManager="TESTQM"/>
    </jmsQueueConnectionFactory>
    <jmsQueue jndiName="jms/SimpleQ">
    	<properties.wmqJms baseQueueManagerName="TESTQM" baseQueueName="LQ"/>
    </jmsQueue>

    <applicationMonitor updateTrigger="mbean"/>
</server>
-------------------------

