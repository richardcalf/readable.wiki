This page will briefly describe how to change the CloudWatch log levels for Quadient Scaler. 

The example here will focus on Scalers server.log file.

Description:
If a user wants to change the log level for one of the Loggers please follow these instructions.

1. ssh into your linux instance

2. browse to scalers /config/ directory

3. modify the file [logger_config_server.xml] using vi

4. navigate to the **Loggers** section of the xml tags

5. navigate to the desired Logger and modify the 'level' element of the Logger tag to be the desired log level, "Error" or "Info" for example

6. save the file and exit vi

7. restart the [rsyslog.service] service.

8. to confirm, use less to examine the latest output log values in your server.log file

