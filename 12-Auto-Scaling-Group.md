### CloudWatch Alarms & Scaling

### Remember that ASG will need a launch template
* This allows you to create a saved instance configuration that can be reused, shared and launched at a later time. 
* Templates can have multiple versions

### Scaling Policies
## Dynamic Scaling
* -Target Tracking Scaling, eg I want the average ASG CPU to stay around 40%
* Simple / Step Scaling
* -When a CloudWatch alarm is triggered (eg CPU > 70%), then add say 2 units
* -When a CloudWatch alarm is triggered (eg CPU < 30%), then remove say 1 units


## Scheduled Scaling
* Anticipate a scaling based on known usage patterns, eg increase the min capacity to 10 at 5 pm on Fridays

## Predictive scaling
* Continuosusly forecast load and schedule scaling ahead


## Metrics to scale on
* **CPUUtilization**: Average CPU
* **RequestCountPerTarget**: To make sure the number of requests per EC2 instances is stable
* **Average Network In/Out**: If your application is network bound
* **Any custom metric**: (that you push using CloudWatch)

## Scaling Cooldowns
* After a scaling activity happens, you are in the cooldown period (default 300 seconds)
* During this period, the ASG will not launch or terminate additional instances ( to allow for metrics to stabilize)

## Instance Refresh
* Goal is to update launch template and then re-create all EC2 instances