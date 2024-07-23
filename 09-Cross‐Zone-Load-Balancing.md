* Each load balancer instance distributes evenly across all registered in all AZs
* It ensures traffic is evenly distibuted among the instances irrespective of which AZ they are located in.


### For ALB
* Enabled by default ( cn be disabled at the Target Group level)
* No changes for inter AZ data

### For NLB and GWLB
* Disabled by default
* You pay charges for inter AZ data if enabled