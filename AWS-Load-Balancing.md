The 3 offers:

- Classic Load Balancing (OSI Layers 4 and 7)
- Application Load Balancing (OSI Layer 7)
- Network Load Balancing (OSI Layer 4)


## Evolution of AWS load balancing
![Evolution of AWS Load Balancing](https://github.com/felipe-gdr/wiki/blob/master/images/network-load-balancer/aws-evolution_aws_load_balancing.jpg)

## Main differences

- **network load balancing cannot assure availability of the application**

> The first difference is that the Application Load Balancer (as the name implies) works at the Application Layer (Layer 7 of the OSI model). The network load balancer works at layers 3 & 4 (network and transport layers). **The network load balancer just forward requests** whereas **the application load balancer examines the contents of the HTTP request header to determine where to route the request**. So, the application load balancer is performing content based routing.

> The other difference between the two is important because network load balancing cannot assure availability of the application. This is because it bases its decisions solely on network and TCP-layer variables and has no awareness of the application at all. Generally a network load balancer will determine “availability” based on the ability of a server to respond to ICMP ping, or to correctly complete the three-way TCP handshake. An application load balancer goes much deeper, and is capable of determining availability based on not only a successful HTTP GET of a particular page but also the verification that the content is as was expected based on the input parameters.

> If end to end encryption is a requirement it would make more sense to use a level 4 network load balancer instead of a level 7 load balancer

## Comparison between the 3 AWS Load Balancer offerings:

https://aws.amazon.com/elasticloadbalancing/features/#compare

https://medium.com/containers-on-aws/using-aws-application-load-balancer-and-network-load-balancer-with-ec2-container-service-d0cb0b1d5ae5
https://medium.com/awesome-aws/aws-difference-between-application-load-balancer-and-network-load-balancer-cb8b6cd296a4