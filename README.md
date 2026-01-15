<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-security)

**Author:** Juan Hernández  
**Email:** juanm.h.t@outlook.com

---

## VPC Traffic Flow and Security

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a virtual private cloud that lets you launch AWS resources in a logically isolated network. It is useful because it provides enhanced security, control over network configurations, and the ability to define custom routing.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to build a virtual private cloud and understand traffic flow and security. I configured subnets, route tables, and security groups to manage network communication. 

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was all the default settings that AWS sets up for us as users.

### This project took me...

This project took me like one hour.

---

## Route tables

Route tables are components of an Amazon VPC that determine how network traffic is directed between subnets and internet gateways. They contain a set of rules, called routes, that specify where network traffic should be sent based on its destination.

Because they define the paths for network traffic to reach the internet. Without a route table that includes a route to an internet gateway, instances in the subnet cannot communicate with external resources.

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

Routes are defined by their destination and target, which mean the destination specifies the range of IP addresses that the route applies to, while the target indicates where traffic should be sent. 

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of the internet gateway. 

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-security_0a07b191)

---

## Security groups

Security groups are virtual firewalls that control inbound and outbound traffic at the instance level in a VPC. They act as a barrier, allowing or denying traffic based on specific rules defined by the user. 

### Inbound vs Outbound rules

Inbound rules are settings that control which traffic is allowed to enter an instance from the internet or other resources. I configured an inbound rule that allows any IP address to access my resources. 

Outbound rules are settings that control which traffic is allowed to leave an instance to enter the internet or other resources. By default, my security group's outbound rule allows all traffic. 

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

Network ACLs are virtual firewalls that control inbound and outbound traffic at the subnet level in a VPC. They act as an additional layer of security, allowing or denying traffic based on rules defined by the user.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that security groups control traffic at the instance level, while network ACLs control traffic at the subnet level. 

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will allow all traffic. This means that unless specific rules are added to deny certain traffic, all incoming and outgoing traffic is permitted. 

In contrast, a custom ACL’s inbound and outbound rules are automatically set to deny all traffic by default. This means that unless specific rules are added to allow certain traffic, all incoming and outgoing traffic is blocked. 

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-security_4faeb056)

---

---

---
