This page will briefly describe the basics steps required to apply patches to instances with Auto Scaling Groups

1. Increase the desired capacity of the Auto Scaling Group (ASG) from 1 to 2 if there is only one instance currently in the ASG.

2. Detach one instance from the ASG.

3. Create a pre-patch AMI (Amazon Machine Image) from the detached instance.

4. Run ODP (On-Demand Patching) using the automated CloudTrail (CT) process.

5. Create a new AMI from the patched instance.

6. Update the ASG configuration with the new AMI ID created from the patched instance.

7. Terminate one of the existing instances in the ASG; the ASG will automatically launch a new instance using the updated AMI.

8. Verify that the application is running correctly on the new instance in the ASG.

9. If the application is not functioning correctly, revert the ASG configuration to the previous AMI ID.

10. Detach the new instance from the ASG as we would need to troubleshoot the issue

