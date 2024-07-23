* Operates at Layer 3 (Network Layer) - IP packets
* Manage a fleet of 3rd Party network virtual appliances in AWS, eg Firewalls, Intrusion Detection and Prevention Systems, Deep Packet Inspection Systems, payload manipulation etc

* Combines Transparent Network Gateway (single entry/exit for all traffic) and Load Balancer (distributes traffic to targets)
* Uses the GENEVE protocol on port 6081

### GLB Target Groups
* EC2 instances
* IP Addresses - must be private IPs