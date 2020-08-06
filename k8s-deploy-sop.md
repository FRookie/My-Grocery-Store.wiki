---
id: XXX-k8s-deploy-sop
title:  XXX Kubernetes Deploy SOP
sidebar_label: XXX Kubernetes Deploy SOP
---

> Please make sure all configured URL is working with backend before start.

## 1. Login
![]()

## 2. Add Namespace
:::note  Click add Namespace
![](https://github.com/FRookie/-/blob/master/1.png)
:::
:::note  
Name : ccm-prd  
CPU Limit : 2000  
Memory Limit : 2048  
![](https://github.com/FRookie/-/blob/master/2.png)
:::

## 3. Back End
### 3.1. Deploy Workloads
:::note  Click Resource -> Workloads, Then click Deploy Button :
![](https://github.com/FRookie/-/blob/master/3.png)
:::
### 3.1.1. Information
:::note  
Name : ccm-eco-backend  
Workload Type : 2  
Docker Image : harbor.wistron.com/k8swhqplm/ccm-backend:1.0.508  
Namespace :  ccm-prd  
Port Name : 8080tcp801  
Publish the container port : 8080  
Protocol : TCP  
As a : NodePort(On every node)  
On listening port : 80  
![](https://github.com/FRookie/-/blob/master/4.png)
:::
### 3.1.2. Command
:::note  
Entrypoint : java  //java -Xms512m -Xmx1024m 若需上傳大文件，可添加此設定(在application啟動的時候預先给定jvm的大小)  
Command : -jar /app/app.jar --spring.profiles.active=prd  
Working Dir : /app  
Console : Interactive & TTY (-i -t)  
Auto Restart : Always  
Stop Timeout : 30  
![](https://github.com/FRookie/-/blob/master/5.png)
:::
### 3.1.3. Networking
:::note  
PLM PRD no host name so Hostname and Subdomain is no need to set.  
Use Host's Network Namespace : No  
DNS Policy : ClusterFirst  
![](https://github.com/FRookie/-/blob/master/6.png)
:::
### 3.1.4 Labels & Annotations
:::note  
Labels  
Key : workload.user.cattle.io/workloadselector  
Value : deployment-ccm-prd-ccm-eco-backend  

Annotations  
Key : cattle.io/timestamp  
Value : No need to set    
![](https://github.com/FRookie/-/blob/master/7.png)
:::
### 3.1.5 Security & Host Config
:::note  
Run as Non-Root : No  
Read-Only Root Filesystem : No  
Memory Limit : Limit to : 2048  
CPU Limit : Limit to : 1500     
![](https://github.com/FRookie/-/blob/master/8.png)
:::
### 3.2. Add Ingress
:::note  Click Load Balancing, Add Ingress
![](https://github.com/FRookie/-/blob/master/9.png)
:::
#### 3.2.1 Information
:::note  
Name : ccm-eco-backend  
Namespace : ccm-prd  
Choose Specify a hostname to use  
Request Host : ccmprd.k8sprd-whq.k8s.wistron.com  
Choose + Workload  
Target : ccm-eco-backend  
Port : 8080  
![](https://github.com/FRookie/-/blob/master/10.png)
:::
#### 3.2.2 Labels & Annotations
:::note  Click Add Label
![](https://github.com/FRookie/-/blob/master/11.png)
:::
:::note  
Key : cattle.io/creator  
Value : norman  
![](https://github.com/FRookie/-/blob/master/12.png)
:::
:::note  Click Add Annotation
![](https://github.com/FRookie/-/blob/master/13.png)
:::
:::note  
Key : field.cattle.io/ingressState  
Value : {}   
![](https://github.com/FRookie/-/blob/master/15.png)
:::

## 4. Front End
### 4.1. Add Config
:::note  Click Resources > Config > Add Config Map
![](https://github.com/FRookie/-/blob/master/16.png)
:::
:::note  Name: nginx-conf-prd
Namespace : ccm-prd
Key : nginx.conf  
Value :[Smart PLM Deploy SOP_Add config Config Map Values Value](https://github.com/FRookie/-/blob/master/17.png)  
![](https://github.com/FRookie/-/blob/master/18.png)
:::
### 4.2. Deploy Workloads 
:::note  Click Resource -> Workloads, Then click Deploy Button 
![](https://github.com/FRookie/-/blob/master/19.png)
:::
#### 4.2.1 Information
:::note  
Name : ccm-eco-frontend  
Docker Image  : harbor.wistron.com/k8swhqplm/ccm-frontend:1.0.513  
Workload Type : 1  
Namespace : ccm-prd  

Port Mapping  
Port Name : 80tcp803  
Publish the container port : 80  
Protocol : TCP  
As a : Layer-4 Load Balancer  
On listening port : 80  
![](https://github.com/FRookie/-/blob/master/20.png)
:::
#### 4.2.2 Volumes
:::note Click Add Volume > Choose Use a Config Map
![](https://github.com/FRookie/-/blob/master/21.png)
:::
:::note  
Volume Name : (default value)  
Default Mode : (default value)  
Optional : No  
Config Map Name : nginx-conf-prd  
Items : All Keys  
Mount Point : /etc/nginx/nginx.conf  
Sub Path in Volume : nginx.conf  
Read-Only : false  
![](https://github.com/FRookie/-/blob/master/22.png)
:::
#### 4.2.3. Labels & Annotations
:::note  Click Add Label
![](https://github.com/FRookie/-/blob/master/23.png)
:::
:::note  
Key : app  
Value : ccm-eco-frontend  
Key : workload.user.cattle.io/workloadselector  
Value : deployment-ccm-prd-ccm-eco-frontend  
![](https://github.com/FRookie/-/blob/master/24.png)
:::
:::note Click Add Annotation
![](https://github.com/FRookie/-/blob/master/25.png)
:::
:::note 
Key : cattle.io/timestamp
![](https://github.com/FRookie/-/blob/master/26.png)
:::
### 4.3. Manual Create Service
:::note Click Service Discovery > Add Record
![](https://github.com/FRookie/-/blob/master/27.png)
:::
:::note 
Name : ccm-eco-frontend-svc  
Namespace : ccm-prd  
Choose The set of pods which match a selector  
Click +Add Selector  
Label : app  
Value : ccm-eco-frontend  
![](https://github.com/FRookie/-/blob/master/28.png)
:::
:::note 
As a : Cluster IP (Internal only)  
Published IP Addresses : Only ready endpoints  
![](https://github.com/FRookie/-/blob/master/29.png)
:::
:::note 
Port Name : tcp80  
Publish the service port : 80  
Protocol : TCP  
Target Port : 80  
![](https://github.com/FRookie/-/blob/master/30.png)
:::
### 4.4. Add Ingress
:::note Click Load Balancing, Add Ingress
![](https://github.com/FRookie/-/blob/master/31.png)
:::
### 4.4.1. Information
:::note  
Name : ccm-eco-frontend  
Namespace : ccm-prd  
Choose Specify a hostname to use  
Request Host : ecoprd.k8sprd-whq.k8s.wistron.com  
Click +Service  
Target : ccm-eco-frontend-svc  <- This Target is Manual Create Service name.  
Port : 80  
![](https://github.com/FRookie/-/blob/master/32.png)
:::
### 4.4.2. SSL/TLS Certificates
:::note  Use default ingress controller certificate
![](https://github.com/FRookie/-/blob/master/33.png)
:::
### 4.4.3. Labels & Annotations
:::note Click Add Label
![](https://github.com/FRookie/-/blob/master/34.png)
:::
:::note 
Key : cattle.io/creator  
Value : norman  
![](https://github.com/FRookie/-/blob/master/35.png)
:::
:::note Click Add Annotation
![](https://github.com/FRookie/-/blob/master/36.png)
:::
:::note 
Key : field.cattle.io/ingressState  
Value : {} 
![](https://github.com/FRookie/-/blob/master/37.png)
:::

## 5. Keycloak
:::note Login Keycloak PRD
![](https://github.com/FRookie/-/blob/master/38.png)
:::
:::note Click Clients > SmartPLM
![](https://github.com/FRookie/-/blob/master/39.png)
:::
:::note Add URL to Valid Redirect URIs
![](https://github.com/FRookie/-/blob/master/40.png)
:::

## 6. Enable SSL / TLS
:::note Open Git
![](https://github.com/FRookie/-/blob/master/41.png)
:::
### 6.1. Generate a Private Key
:::note genrsa  -out  smartplm.wistron.com.key
![](https://github.com/FRookie/-/blob/master/42.png)
:::
### 6.2. Generate a CSR (Certificate Signing Reqeust)
:::note 
req -new -key smartplm.wistron.com.key -out smartplm.wistron.com.csr

Information :  
Country Name (2 letter code) [AU]:TW  
State or Province Name (full name) [Some-State]:Xizhi  
Locality Name (eg, city) []:Taipei  
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Wistron  
Organizational Unit Name (eg, section) []:MLL200  
Common Name (e.g. server FQDN or YOUR name) []:smartplm.wistron.com  
Email Address []:(Input an email address)

Please enter the following 'extra' attributes  
to be sent with your certificate request  
A challenge password []: (Please refer Administrator密碼 document)  
An optional company name []:Wistron  
![](https://github.com/FRookie/-/blob/master/43.png)
:::
### 6.3. Request a certificate
:::note Link to [Wistron certificate sever](https://adca.wistron.com/certsrv/), Click Request a certificate
![](https://github.com/FRookie/-/blob/master/44.png)
:::
:::note 
Copy & Paste the CSR contentMUST includes  ----BEGIN CERTIFICATE REQUEST----- &  -----END CERTIFICATE REQUEST-----  
Certificate Template : Wistron Web Server  
Additional Attributes : san:dns=smartplm.wistron.com  
![](https://github.com/FRookie/-/blob/master/45.png)
:::
### 6.4. Download certificate
:::note Choose Base 64 encoded, click Download certificate
![](https://github.com/FRookie/-/blob/master/46.png)
:::
### 6.5 Add certificate
:::note Click Resources > Secrets > Certificates > Add certificate
![](https://github.com/FRookie/-/blob/master/47.png)
:::
:::note Click Resources > Secrets > Certificates > Add certificate
![](https://github.com/FRookie/-/blob/master/48.png)
:::
### 6.6 Edit portal ingress
:::note Click Edit
![](https://github.com/FRookie/-/blob/master/49.png)
:::
:::note Choose smartplm certificate 
![](https://github.com/FRookie/-/blob/master/49.png)
:::

