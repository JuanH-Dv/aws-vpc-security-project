<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Juan Hernández  
**Email:** juanm.h.t@outlook.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

I'm doing this project to learn the core of AWS networking by creating my own Virtual Private Cloud (VPC) and to learn how to create a secure, isolated network environment in the cloud.

### What is Amazon VPC?

It is a service that allows you to create a private, isolated virtual network in the AWS cloud. It is useful because it provides secure & customizable networking, enabling you to control your own IP address ranges, subnets, route tables, and sec. settings

In today's project, I used Amazon VPC to build a virtual private cloud, which serves as the networking backbone for my AWS resources. I defined an IPv4 CIDR block to establish the IP address range for my VPC and created subnets within it. 

### Personal reflection

This project took me like an hour.

One thing I didn't expect in this project was that there was a VPC already set up  in my account.  

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will access the VPC console in AWS in order to prepare my environment and making sure I have the necessary access to start building. 

### How VPCs work

VPCs are virtual networks in the cloud that allow you to securely launch and manage AWS resources in a private, isolated environment. 

### Why there is a default VPC in AWS accounts

There was already a default VPC in my account ever since my AWS account was created. This is because AWS automatically provisions a default VPC to provide a ready-to-use virtual network for launching resources. 

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

To set up my VPC, I had to define an IPv4 CIDR block, which is a range of IP addresses used to identify a network. It follows a specific format, such as 10.0.0.0/16, where the number after the slash indicates the size of the network. 

---

## Subnets

### What I did in this step

In this step, I will launch a subnet inside my VPC so I can start planning where different resources will live and operate.

### Creating and configuring subnets

Subnets are smaller, isolated segments of a VPC's IP address range. There are already subnets existing in my account, one for every availability zone within the region I selected when I created the VPC.

### Public vs private subnets

Public subnets allow direct communication with the internet through an internet gateway, while private subnets are isolated and lack direct internet access. A subnet is classified as public only if it has a route to an internet gateway. 

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled auto-assign public IPv4 addresses. This setting makes sure that instances launched in the subnet automatically receive a public IP address. 

---

## Internet gateways

### What I did in this step

In this step, I will connect my VPC to the internet using an Internet Gateway so my resources can communicate beyond my private space.

### Setting up internet gateways

Internet gateways are components that enable communication between a VPC and the internet.

Attaching an internet gateway to a VPC means enabling communication between the VPC and the internet, allowing resources in public subnets to access external services and the web. If I missed this step, my public subnets would not have internet access.

![Image](http://learn.nextwork.org/thoughtful_azure_glamorous_nectarine/uploads/aws-networks-vpc_4ae90410)

---

---

---
