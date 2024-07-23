### Why use a load balancer?

* Spread load across multiple downstream instances
* Expose a single point of access (DNS) to your app
* Seamlessly handle failures of downstream instances
* Do regular health checks to your instances
* Provide SSL termination (HTTPS) for your websites
* Enforce stickness with cookies
* High availability across zones
* Separate public traffic from private traffic


### Elastic Load Balancer
* An ELB is a managed load balancer
* It costs less to setup your own load balancer but it will be a lot more effort on your end
* It is integrated with many AWS offerings/Services
** EC2, EC2 Auto scaling groups, CloudWatch, Route 53, AWS WAF, AWS Global Accelerator

### AWS has 4 types of managed load balancers
* Classic load balancers (CLB) - deprecated 
* Application load balancers (ALB) - http, https, websocket
* Network load balancers (NLB) - TCP, TLS, UDP
* Gateway load balancers (GWLB) - operates at layer 3 (Network layer) - IP protocol

### Load Balancers, Security Groups and EC2 Instances
* By default, if an EC2 instance has a public IP and you allow security group for http, then if tit is part of a target group on a load balancer, it can be accessed through the DNS of the load balancer as well as the public IP of the EC2 instance.
* However, can edit the security group inbound rules for the http to allow only traffic from the security group of the load balancer.
* This ensures that the EC2 instance can only be publicly accessed through the load balancer.

### Load balancer Listeners, Rules, Conditions and Actions
* A listener is a process that checks for connection requests, using the protocol and port that you configure. Before you can use ALB, you must define at least one listener. It listens for connection requests from clients.
* Rules defined for the listeners determine how the load balancer will route requests to the targets that you register, such as EC2 instances.
* Every Rule has a default action, or default rule. It cannot be deleted and is always performed last. You can define additional rules which can consists of a priority, one or more conditions, and one or more actions. NOTE: that default rules can't have conditions because if none of the conditions in the custom rules are not met, then the action for the default rule is performed.
* The action with the lowest priority is performed first. Each rule must include exactly one of the following actions: forward, redirect, or fixed-response, and it must be the last action to be performed.


* Rules determine where traffic is directed to by the load balancer. 