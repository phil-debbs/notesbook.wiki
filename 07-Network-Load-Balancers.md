### Layer 4 (TCP and UDP traffic)

Allows
* To forward TCP & UDP traffic to your instances. 
* To handle millions of requests per second.
* Low latency ~ 100 ms (vs 400 ms for ALB).


IMPORTANT NOTE
* NLB has ONE static IP per AZ, and supports assigning Elastic IP (helpful for whitelisting specific IPs)

### NLB Target groups
* EC2 instances
* IP Addresses- must be private IPs
* ALB

### Note
* Health check for NLB supports 3 different protocols: TCP, HTTP, and HTTPS 
* This is unlike the ALB which supports only HTTP and HTTPS protocols