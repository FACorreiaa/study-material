# study-material

TechWorld with Nana

https://youtu.be/xo5V9g9joFs?si=LvyVv8_O01sYb28I

The video "Proxy vs Reverse Proxy vs Load Balancer | Simply Explained" by TechWorld with Nana likely provides a clear and concise explanation of the differences and roles of a proxy, reverse proxy, and load balancer. Here's a summary of the concepts:

Proxy: A proxy server acts as an intermediary between a client (such as a user's device) and the internet. The client sends requests to the proxy, which then forwards these requests to the internet on behalf of the client. The response from the internet is then sent back to the client via the proxy. This setup can be used for anonymity, content filtering, and improved performance.

Reverse Proxy: A reverse proxy, on the other hand, sits in front of the server(s) and handles incoming client requests. It forwards these requests to one of the backend servers and then sends the server's response back to the client. A reverse proxy can provide benefits like load balancing, caching, SSL encryption, and security enhancements by hiding the internal architecture of the backend servers from the client.

Load Balancer: A load balancer is a specialized type of reverse proxy that distributes incoming requests across multiple servers. Its main function is to ensure that no single server becomes overwhelmed, thus providing high availability and reliability. It can use different algorithms like round-robin, least connections, or IP hash to decide how to distribute the traffic.

In essence:

A proxy server forwards client requests to the internet.
A reverse proxy forwards incoming requests from the internet to backend servers.
A load balancer distributes requests evenly across a group of backend servers to optimize performance and reliability.
Feel free to watch the video for a more visual and in-depth explanation!

https://youtu.be/iInUBOVeBCc?si=xSyOwoGKaQgqccHT

The video titled "NGINX Tutorial - What is Nginx" by TechWorld with Nana likely provides an introduction to NGINX, including how it works and its use cases. Here's an overview:

What is NGINX?

NGINX (pronounced "Engine X") is a high-performance web server and reverse proxy server. It's widely known for its ability to handle a large number of concurrent connections efficiently. Apart from serving static content (like HTML, CSS, images), NGINX can also function as a reverse proxy, load balancer, and even a mail proxy server.
NGINX as a Web Server:

NGINX can serve static files quickly and efficiently, making it a popular choice for websites with high traffic. It's designed to use asynchronous, event-driven architecture, which allows it to handle many connections with a low memory footprint.
Reverse Proxy with NGINX:

As a reverse proxy, NGINX can forward incoming client requests to backend servers, providing features like load balancing, SSL termination, and caching. This setup is useful for protecting and optimizing backend services.
Load Balancing with NGINX:

NGINX can distribute traffic across multiple servers to ensure that no single server becomes a bottleneck. This improves reliability and scalability. It supports various load balancing algorithms like round-robin, least connections, and IP hash.
Other Features:

Caching: NGINX can cache responses to improve the performance of serving repeated content.
SSL/TLS Termination: It can handle SSL encryption, decrypt incoming traffic, and forward it as plain text to backend servers.
Security: NGINX can help protect backend services by filtering requests, rate-limiting, and acting as a web application firewall.
Use Cases:

High-traffic websites: Many popular platforms use NGINX to handle millions of requests per second.
Microservices architecture: NGINX can serve as a reverse proxy and load balancer in distributed systems.
API Gateway: It can manage and route API requests to various microservices.
Why NGINX?

It's known for speed, stability, and being resource-efficient, especially compared to traditional web servers like Apache.
It's highly configurable, allowing for various optimizations and features suited to different use cases.
Watching the full video will give you a detailed explanation with visual examples, configurations, and practical demonstrations of NGINX.

# Ingress controller

An Ingress Controller is a vital component in Kubernetes for managing external access to services within a Kubernetes cluster. It works in conjunction with the Ingress resource, which defines rules for how external traffic should be routed to internal services. Here's a breakdown of how an Ingress Controller works:

1. Ingress Resource & Controller
Ingress Resource: This is a Kubernetes API object that defines the rules for how traffic should be routed. For example, it specifies which URLs should map to which services and whether SSL/TLS termination should be used.
Ingress Controller: This is a component (usually deployed as a pod or set of pods) that watches the Kubernetes API for Ingress resource changes and configures a load balancer, such as NGINX or HAProxy, based on those rules.
2. How It Works
Deployment: The Ingress Controller is deployed in the Kubernetes cluster. It can be based on various implementations, such as NGINX, Traefik, HAProxy, or AWS Application Load Balancer (ALB).
Monitoring Ingress Resources: The Ingress Controller continuously monitors the Kubernetes API for any changes to Ingress resources. Whenever a new Ingress resource is created or modified, the Ingress Controller updates its configuration.
Traffic Routing: The Ingress Controller manages the routing of external traffic based on the rules defined in the Ingress resources. It directs the incoming traffic to the appropriate Kubernetes service, which in turn forwards the traffic to the correct pods.
Load Balancing: The Ingress Controller also provides load balancing. If multiple pods are backing a service, the controller can distribute the incoming traffic evenly among them.
SSL/TLS Termination: Ingress Controllers can handle SSL/TLS termination. This means they can decrypt incoming HTTPS requests and forward them as HTTP requests to the backend services. This is especially useful for secure communication.
Path and Host-based Routing: Ingress rules can define how to route traffic based on the request's URL path or host. For example, traffic to example.com/api can be routed to a different service than traffic to example.com/web.
3. Example Use Case
Imagine you have a Kubernetes cluster running two services: one for a web frontend and another for an API backend. An Ingress resource can define rules to route:

Requests to example.com/web to the web service.
Requests to example.com/api to the API service.
The Ingress Controller will configure the underlying load balancer (e.g., NGINX) to route the traffic according to these rules.

4. Common Ingress Controllers
NGINX Ingress Controller: A popular option for its performance and feature set.
Traefik: Known for dynamic configuration and being cloud-native.
HAProxy: Highly efficient and suitable for low-latency requirements.
Cloud-based Controllers: Such as AWS ALB Ingress Controller or Google Cloud Ingress.
5. Workflow Summary
User: Sends a request to the cluster's external IP or domain name.
Ingress Controller: Receives the request and checks the Ingress rules to determine which service should handle it.
Service: Forwards the request to the appropriate pods, handling the actual response.
6. Benefits
Centralized Traffic Management: Instead of having external traffic routed individually to each service, the Ingress Controller provides a single point of management.
Simplified Configuration: Using Ingress resources, you can easily manage complex traffic routing rules.
SSL/TLS Handling: Simplifies the management of secure connections.
This makes the Ingress Controller a powerful tool for managing how external traffic is routed to your internal Kubernetes services.

# Session storage vs JWT

The video from ByteByteGo explains the key differences between Session-based authentication and JWT (JSON Web Token) authentication. It highlights that Sessions are typically stored server-side, often in a database or memory, and require the server to validate the session ID for each request. JWTs, in contrast, are stateless, self-contained tokens that the client holds and sends with requests. JWTs simplify scaling by reducing the server load but require careful handling of token expiration and security. Each approach has trade-offs in terms of performance, scalability, and security.

Session Auth 
- Separate storage required for storing session information
- Session Authentication
- Scaling also involves the session store

JWT Auth
- No separate storage needed
- Invalidation of JWT is not easy
- Scaling client and server is not easy

For more details, check out the video: ByteByteGo - Session Vs JWT.

# Kubernetes

The video "Kubernetes Crash Course for Absolute Beginners [NEW]" by TechWorld with Nana provides a foundational overview of Kubernetes (K8s), perfect for those new to the platform. Here’s a summary of the essential concepts covered:

What is Kubernetes?
Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. It was originally developed by Google and has become a core part of the cloud-native ecosystem.

Offers:
- High availability
- Performance
- Risk Management

Core Concepts Explained:
Containers and Why They Matter:

Containers package applications and their dependencies, ensuring consistency across different environments (e.g., development, testing, production).
Docker is a popular containerization tool used alongside Kubernetes.
Kubernetes Components:

Node: A worker machine in Kubernetes, which can be either a virtual or physical machine. Nodes run containerized applications and are managed by the control plane.
Cluster: A set of nodes grouped together, managed by Kubernetes.
Control Plane: The component responsible for managing the cluster. It includes:
API Server: The frontend of the control plane, which handles communication with the cluster.
Scheduler: Determines on which node a container should run based on resource availability.
Controller Manager: Ensures the desired state of the cluster, such as scaling applications.
etcd: A distributed key-value store that holds cluster state data.
Virtual Nerwork: connect all nodes together. 
Pods:
A Pod is the smallest deployable unit in Kubernetes. It can contain one or more containers that share the same network namespace and storage.
Typically, a single Pod runs a single container, but in some cases, multiple containers in a Pod can work together (e.g., a main container and a sidecar container).
Deployments:

A Deployment manages the desired state of Pods, such as the number of replicas. It ensures Pods are up and running and replaces them if they fail.
You can use a deployment to update your application without downtime.
Services:

A Service in Kubernetes is an abstraction that defines a logical set of Pods and a policy for accessing them. It decouples the frontend from the backend, allowing Pods to communicate with each other or external traffic to reach the Pods.
Common types of services:
ClusterIP: Exposes the service on an internal IP address, accessible only within the cluster.
NodePort: Exposes the service on each node’s IP at a static port, making it accessible externally.
LoadBalancer: Provisions an external load balancer to expose the service outside the cluster.
Additional Concepts:
Namespaces: Provide a way to divide cluster resources among multiple teams or applications. They are useful for resource isolation.
ConfigMaps and Secrets: Used to manage configuration data and sensitive information, respectively.
ConfigMap: Stores non-sensitive configuration data as key-value pairs.
Secret: Stores sensitive information like passwords and API keys, which are base64 encoded.
Kubernetes Workflow Overview:
Creating a Deployment: You write a YAML file to define the desired state of your application, such as the image to use and the number of replicas.
kubectl: The command-line tool used to interact with the Kubernetes API server and manage your resources.
Scaling: You can scale your application up or down using simple commands or configuration updates.
Rolling Updates and Rollbacks: Kubernetes supports updating your application seamlessly and rolling back if an update fails.
Understanding Kubernetes in Practice:
Kubernetes handles complex orchestration tasks, making it easier to manage and scale applications.
It has built-in mechanisms for self-healing, load balancing, and automated deployments.
For more visual aids and practical demonstrations, watching the full video will help solidify your understanding of these concepts. The crash course includes a hands-on demonstration and a step-by-step guide on setting up a Kubernetes cluster and deploying an application.