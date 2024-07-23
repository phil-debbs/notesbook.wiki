* Security Groups are the fundamental of network security in AWS

* They control how traffic is allowed INTO or OUT OF our EC2 instances. They allow you to control INBOUND and OUTBOUND traffic at the INSTANCE LEVEL. They apply to individual instances.
* Security groups only contain ALLOW rules, ie it ONLY defines rules to ALLOWS INBOUND or OUTBOUND traffic. It does not define DENY rules.
* They can be referenced by IP addresses or by other security groups. 
* They act as "firewall" on EC2 instances
* They regulate access to ports and range of IP addresses

### Note:
* One SG can be attached to multiple instances and also One instance can have multiple SGs attached
* Locked down to a region/VPC combination. ie. you will need to create SGs when different region or VPC.
* They are outside the instances. If traffic is blocked the instance will not notice.
* If your app is not accessible (timeout), then it's a SG issue.
* "connection refused" error is not a SG issue. It's an app issue. It means the SG allowed the traffic, but the app was down or couldn't process.
* All inbound traffic is BLOCKED by default
* All outbound traffic is authorized by default
