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