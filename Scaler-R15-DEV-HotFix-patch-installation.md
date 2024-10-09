HotFix patch location download:



https://university.quadient.com/c/portal/installers/find_installer?id=95388102



InstallerPackage-InspireDesigner-15.0.813.0-HF-Linux64.zip



From the ec2-user /home/ directory


Extract the zip file into dir [/home/ec2-user/Quadient/installers_InspireDesigner-15.0.813.0-HF-Linux64]


replace the [silent_configuration.conf] file from the previous installer [../installers_new]


Use point 3.1 of the silent installation instructions [https://university.quadient.com/group/site/inspire-designer-installation-guide-15-0-en-linux-64/-/webhelp/3+Installation]


Now before I get to the certificates, I want to mention the activated service files for launching services, the ones that are active in the system.


Here: in the directory [/etc/systemd/system/] there are the service files copied for registering which are the active service files: do this to 

see them ] ls -la *.service


Also ] ls -la Inspire*.service (so you can see it's ICM and IPS)


NB that R15 Dev uses -tablename ICMSTORAGE but QA and so on use ICM. I don't know why yet.


Next understand ICM certificates
https://bit.ly/3IOdx9J


When a new version of ICM runs, as you've just installed a new one, it creates a certificates.txt file here 

[/opt/Quadient/InspireInteractive/temp/vcs/vcsCache]


Corresponding to that IPS must have the same certificates in the corresponding 'working cache' directories [/opt/Quadient/Inspire-Designer-data/working/InspireProductionServer-30354-cache/certificates.txt]


Scaler as well..
[/opt/Quadient/InspireScaler/icm/internal/cache/certificates.txt]


Please note that some certificate files have both flavours of connection..
127.0.0.1:30353;SHA256:{sha value here};1
10.128.30.175:30353;SHA256:{sha value here};1


IPS seems to only have [127.0.0.1:30353;]
Please also note inside [InspireProductionServer-30354.service] the line
After=network-online.target InspireLicenseManager.service InspireICM.service