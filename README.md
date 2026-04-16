# alb-demo

# AWS Load Balancing Demo
TechX Internship Take-Home Assignment

Set up two EC2 instances with nginx running on both, then put an Application Load Balancer in front of them. Also tested what happens when one instance goes down.

## EC2 Setup

Launched two t3.micro instances using the Amazon Linux 2023 AMI (ami-0a1b6a02658659c2a) in us-east-2.

For the security group I allowed HTTP (port 80) and SSH from anywhere. Used the same security group for both instances.

When launching each instance I pasted a small script into the User Data field under Advanced Details. This runs automatically when the instance boots and installs nginx.

Server 1 user data:
```bash
#!/bin/bash
yum install -y nginx
echo "<h1>Server 1</h1>" > /usr/share/nginx/html/index.html
echo "OK" > /usr/share/nginx/html/health
systemctl start nginx && systemctl enable nginx
```

Server 2 user data:same thing but "Server 2" in the echo line.

## Target Group

Before making the ALB I had to create a Target Group first.

- Went to EC2 > Target Groups > Create target group
- Type: Instances
- Name: alb-demo-tg
- Protocol: HTTP, Port: 80
- Health check path: /health
- Then added both instances as targets

---

## ALB Setup

- EC2 > Load Balancers > Create > Application Load Balancer
- Name: alb-demo
- Internet-facing, IPv4
- Selected all 3 availability zone subnets (us-east-2a, 2b, 2c)
- Security group: the same one from the EC2 instances
- Listener on port 80 forwarding to alb-demo-tg

Took a couple minutes to provision. Once it showed as Active I copied the DNS name.


## Testing

Opened the ALB DNS url in a browser and kept refreshing — it alternated between showing Server 1 and Server 2 which confirmed the load balancing was working.


## Failover Test

1. Went to EC2 > Instances and stopped Server-1
2. Went to Target Groups > alb-demo-tg > Targets tab and watched Server-1's health status change to unhealthy (took about 30 seconds)
3. Refreshed the ALB URL a bunch of times — only Server 2 was responding
4. Started Server-1 back up and after a minute both servers were healthy again

So even with one instance down the ALB kept routing traffic to the healthy one without any downtime.
