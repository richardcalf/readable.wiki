This page will briefly show how to: Configure Java Messaging Service in Scaler R15.



Setup your JMS-->Broker section in configuration:



/opt/Quadient/InspireScaler/config/configuration.xml



<Jms>
      <Broker>
         <Host>iopmq1.dev.omapps.net</Host>
         <Port>1415</Port>
         <Type>WEBSPHEREMQ</Type>
         <ParallelConsumers>10</ParallelConsumers>
         <Username>SV10043@za.omlac.net</Username>
         <Password>**********</Password>
         <QueueManager>AWDMQ102</QueueManager>
         <Channel>CLIENT.TO.AWDMQ102</Channel>
         <QueuePrefetchCount>1</QueuePrefetchCount>
         <SslEnabled>false</SslEnabled>
      </Broker>
</Jms>



copy the java (com.ibm.mq.allclient-9.1.0.7.jar) library to



/opt/Quadient/InspireScaler/lib-ext/



restart scaler...