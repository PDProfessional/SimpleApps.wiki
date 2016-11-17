##How to access?
http://*****:9080/SimpleJMSWeb


##Preparation

###For tWAS configuration

Resources > JMS > Queue connection factories, create jms/SimpleQCF

Resources > JMS > Queue, create jms/SimpleQ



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



