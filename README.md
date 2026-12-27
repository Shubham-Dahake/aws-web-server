
# AWS EC2 Web Server Deployment using Apache2

## Project Overview

This project demonstrates how to create a custom Virtual Private Cloud (VPC) on Amazon Web Services (AWS), launch an Ubuntu EC2 instance inside a public subnet, configure internet connectivity, and host a static HTML website using the Apache2 web server.

The website is hosted on the EC2 instance and can be accessed through its Public IPv4 address.

**Assignment:** AWS Project Assignment – Set 1, Question 2

**AWS Region:** US East (N. Virginia) – `us-east-1`

**Operating System:** Ubuntu Linux

**Web Server:** Apache2

---

## Question 2 – Assignment Requirements

Create a custom AWS VPC with one public subnet and deploy an Ubuntu EC2 instance. Configure an Internet Gateway, route table, and Security Group. Install Apache or Nginx on the instance, and host a basic HTML webpage accessible through the public IP.

**Implementation:** Apache2 Web Server.

---

## Architecture

```text
                 INTERNET
                    |
                    |
           Internet Gateway
                    |
                    |
          Webpage-RouteTable
                    |
                    |
             Public-Subnet
              10.0.0.0/20
                    |
                    |
              Ubuntu EC2
                    |
                    |
                Apache2
                 Port 80
                    |
                    |
              HTML Website
             /var/www/html
```

---

## AWS Resources Created

| AWS Resource | Configuration |
|---|---|
| Region | us-east-1 |
| VPC Name | webpage-VPC |
| VPC CIDR | 10.0.0.0/16 |
| Subnet Name | Public-Subnet |
| Subnet CIDR | 10.0.0.0/20 |
| Availability Zone | us-east-1a |
| Route Table | Webpage-RouteTable |
| Internet Gateway | Webpage-Internet-Gateway |
| EC2 Operating System | Ubuntu |
| Web Server | Apache2 |

---

## 1. Create a Custom VPC

Created a custom VPC named `webpage-VPC`.

**Configuration:**

- VPC Name: webpage-VPC
- IPv4 CIDR Block: 10.0.0.0/16
- IPv6: Not configured

The VPC provides an isolated virtual network for hosting the web server.

## 2. Create a Public Subnet

Created a public subnet inside the custom VPC.

**Configuration:**

- Subnet Name: Public-Subnet
- Availability Zone: us-east-1a
- IPv4 CIDR Block: 10.0.0.0/20

The subnet is used to deploy the Ubuntu EC2 instance.

## 3. Create and Attach Internet Gateway

Created an Internet Gateway named:

`Webpage-Internet-Gateway`

Attached the Internet Gateway to `webpage-VPC`.

The Internet Gateway allows communication between the VPC and the internet.

## 4. Configure Route Table

Created a route table named:

`Webpage-RouteTable`

Associated the route table with `Public-Subnet`.

**Routes configured:**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

The default route allows internet-bound traffic to reach the Internet Gateway.

## 5. Configure Security Group

Created a Security Group for the Ubuntu EC2 instance.

**Inbound Rules:**

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |

SSH is used to connect to the EC2 instance, while HTTP allows users to access the hosted website.

## 6. Launch Ubuntu EC2 Instance

Launched an Ubuntu EC2 instance inside the custom VPC and public subnet.

**Configuration:**

- AMI: Ubuntu Linux
- Instance Type: [Add instance type]
- VPC: webpage-VPC
- Subnet: Public-Subnet
- Security Group: [Add Security Group name]
- Public IPv4: [Add your current public IP]

The EC2 instance acts as the web server for hosting the website.

## 7. Connect to EC2 Instance

Connected to the Ubuntu EC2 instance using SSH.

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

## 8. Install Apache2 Web Server

Updated Ubuntu packages:

```bash
sudo apt update
```

Installed Apache2:

```bash
sudo apt install apache2 -y
```

Started Apache2:

```bash
sudo systemctl start apache2
```

Enabled Apache2 to start automatically:

```bash
sudo systemctl enable apache2
```

Checked Apache2 service status:

```bash
sudo systemctl status apache2
```

Apache2 should display:

`active (running)`

## 9. Create HTML Website

Apache2 uses the following default document root:

`/var/www/html/`

Created the HTML website:

```bash
sudo nano /var/www/html/index.html
```

Saved the file and restarted Apache2:

```bash
sudo systemctl restart apache2
```

## 10. Test the Website

Tested Apache2 locally using:

```bash
curl http://localhost
```

Opened the website in a browser using the EC2 Public IPv4 address:

```text
http://YOUR_PUBLIC_IP
```

The website should load successfully through the public IP.

### Troubleshooting

If the website does not open, check:

1. EC2 instance is running.
2. Instance has a Public IPv4 address.
3. Internet Gateway is attached to the VPC.
4. Route table has the route `0.0.0.0/0` pointing to the Internet Gateway.
5. Security Group allows inbound HTTP traffic on port 80.
6. Apache2 service is active.

---

## AWS VPC Resource Map
<img width="1637" height="295" alt="Screenshot 2026-12-27 124348" src="https://github.com/user-attachments/assets/a81da1fd-6bd3-4277-969e-878368bdcd7e" />


The AWS VPC Resource Map shows the networking resources created for this project.

**Resources displayed:**

- VPC: webpage-VPC
- CIDR: 10.0.0.0/16
- Public Subnet: Public-Subnet
- Subnet CIDR: 10.0.0.0/20
- Availability Zone: us-east-1a
- Route Table: Webpage-RouteTable
- Internet Gateway: Webpage-Internet-Gateway

The resource map confirms the subnet association with the route table and the Internet Gateway connection.

---

## Project Outcome

Successfully completed the deployment of a static website using Apache2 on an Ubuntu EC2 instance.

<img width="1917" height="1078" alt="Screenshot 2026-12-27 125350" src="https://github.com/user-attachments/assets/3740901c-2ced-420f-bc85-fba001e8210f" />


<img width="1916" height="1077" alt="Screenshot 2026-12-27 125405" src="https://github.com/user-attachments/assets/b333c434-dedb-41a6-a965-978c85477c68" />

<img width="1917" height="1052" alt="Screenshot 2026-12-27 125411" src="https://github.com/user-attachments/assets/d40d0ccf-9336-426f-9faa-20f3c8b138e1" />

---
The following tasks were completed:

- Created a custom AWS VPC.
- Created one public subnet.
- Created and attached an Internet Gateway.
- Configured a route table.
- Associated the route table with the public subnet.
- Configured Security Group inbound rules.
- Launched an Ubuntu EC2 instance.
- Installed and configured Apache2.
- Created a static HTML webpage.
- Hosted the website using Apache2.
- Tested website access using the EC2 Public IPv4 address.



---

## Conclusion

This project demonstrates how to deploy a static website on AWS using Amazon EC2 and Apache2.

A custom VPC, public subnet, Internet Gateway, route table, and Security Group were configured to provide network connectivity.

An Ubuntu EC2 instance was launched, Apache2 was installed, and a static HTML website was hosted successfully.

This project provides practical experience with AWS networking, EC2 deployment, Linux administration, Security Groups, and Apache2 web server configuration.
