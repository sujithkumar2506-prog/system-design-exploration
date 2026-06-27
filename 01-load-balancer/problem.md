# Load Balancer
Load balancing is process of distributing the traffic requests of system to distribute across server thereby maintaning performance, monitoring activeness of servers and improving utilization of servers
# Aim
The main goal of Load Balancer is no single server gets overloaded and ensuring reliability, performance and resource utilization
literally spreading traffic across a pool of healthy servers
## Analogy
Acts like a traffic cop where distributes traffic requests across servers

## Load Balancer types
Hardware based
Software based
Network Load Balancer
Application Load Balancer

## LB components
Data plane  -> deals forwarding traffic to backend servers
Control plane -> deals with health checks, configure algorithm, register and remove backend server( auto scaling)
#### walkthrough
client --> frontend listener --> routing engine --> backend pool|---> server 1
                                                                |---> server 2
                                                                |---> server 3

## keywords
Latency, Throughput, Concurrent connections(the connections established with backend server but it may not be actively interact with backend site)
traffic spike, traffic burst -> suddenly see a large number of users interact with backend server. load balanced must be defined to handle this traffic spike.
ingress bandwidth -> size of all requests reaching backend server or load balancer
egress bandwidth -> size of all responses going out of backend server
Healthcheck --> monitoring activeness of servers.
Healthcheck has its own overhead, it generate traffic to 1000 servers. with every 5 seconds
in this case healthcheck = 1000/5 -> 200checks per second. healthchecking will not be bottleneck compared to user traffic.


### Load balancer care of handle many active connections and forward incominng traffic to backend servers

