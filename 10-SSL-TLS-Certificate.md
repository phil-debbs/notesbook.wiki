### SSL (Secure Socket Layer) / TLS (Transport Layer Security) - newer version of SSL
* An SSL Cert allows traffic between your clients and your load balancer to be encrypted in transit (in-flight encryption)
* Public SSL certificates are issued by Certificate Authotiries (CA) like Comodo, Symantec, GoDaddy, GlobalSign, Digicert, Letsencrypt, etc
* Attaching an SSL cert enables the traffic between clients to be encrypted


###
* The load balancer uses an X.509 cert
* You can manage certs using ACM (AWS Certificate Manager)
* You can upload your own server certs to ACM if needs be.


### For HTTPS listeners on load balancers
* You must specify a default cert
* You can add an optional list of certs to supprt multiple domains
* Clients can use SNI (Server Name Indication) to specify the hostname they reach
* Ability to specify a security policy to support older versions of SSL/TLS (legacy clients)


### SNI (Server Name Indication)
* Helps to load multiple SSL certs to one web server ( to serve multiple websites)
* It's a "newer" protocol and requires the client to INDICATE the hostname of the target "SERVER NAME" in the initial SSL handshake
* The serve will then find the correct cert, OR return the default one

*NOTE
* Only works for ALB and NLB (i.e newer generations of load balancers), CloudFront
* Doesn't work with Classic load balancers