---
id: XXX-k8s-deploy-sop
title:  XXX Kubernetes Deploy SOP
sidebar_label: XXX Kubernetes Deploy SOP
---

> Please make sure all configured URL is working with backend before start.

## 1. Login
![1](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/1.png)

## 2. Add Namespace
:::note  Click add Namespace
![2](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/2.png)
:::
:::note  
Name : XXX  
CPU Limit : 2000  
Memory Limit : 2048  
![3](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/3.png)
:::

## 3. Back End
### 3.1. Deploy Workloads
:::note  Click Resource -> Workloads, Then click Deploy Button :
![4](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/4.png)
:::
### 3.1.1. Information
:::note  
Name : XXX-backend  
Workload Type : 2  
Docker Image : harbor.XXX.com/XXX/XXX-backend:1.0.508  
Namespace :  XXX  
Port Name : 8080tcp801  
Publish the container port : 8080  
Protocol : TCP  
As a : NodePort(On every node)  
On listening port : 80  
![5](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/5.png)
:::
### 3.1.2. Command
:::note  
Entrypoint : java  //java -Xms512m -Xmx1024m 若需上傳大文件，可添加此設定(在application啟動的時候預先给定jvm的大小)  
Command : -jar /app/app.jar --spring.profiles.active=prd  
Working Dir : /app  
Console : Interactive & TTY (-i -t)  
Auto Restart : Always  
Stop Timeout : 30  
![6](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/6.png)
:::
### 3.1.3. Networking
:::note  
PLM PRD no host name so Hostname and Subdomain is no need to set.  
Use Host's Network Namespace : No  
DNS Policy : ClusterFirst  
![7](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/7.png)
:::
### 3.1.4 Labels & Annotations
:::note  
Labels  
Key : workload.user.cattle.io/workloadselector  
Value : deployment-XXX-backend  

Annotations  
Key : cattle.io/timestamp  
Value : No need to set    
![8](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/8.png)
:::
### 3.1.5 Security & Host Config
:::note  
Run as Non-Root : No  
Read-Only Root Filesystem : No  
Memory Limit : Limit to : 2048  
CPU Limit : Limit to : 1500     
![9](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/9.png)
:::
### 3.2. Add Ingress
:::note  Click Load Balancing, Add Ingress
![10](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/10.png)
:::
#### 3.2.1 Information
:::note  
Name : XXX-backend  
Namespace : XXX  
Choose Specify a hostname to use  
Request Host : XXX.k8sprd-XXX.k8s.XXX.com  
Choose + Workload  
Target : XXX-backend  
Port : 8080  
![11](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/11.png)
:::
#### 3.2.2 Labels & Annotations
:::note  Click Add Label
![12](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/12.png)
:::
:::note  
Key : cattle.io/creator  
Value : norman  
![13](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/13.png)
:::
:::note  Click Add Annotation
![14](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/13.png)
:::
:::note  
Key : field.cattle.io/ingressState  
Value : {}   
![15](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/15.png)
:::

## 4. Front End
### 4.1. Add Config
:::note  Click Resources > Config > Add Config Map
![16](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/16.png)
:::
:::note  Name: nginx-conf-prd
Namespace : XXX
Key : nginx.conf  
Value :[XXX Deploy SOP_Add config Config Map Values Value]()  
![17](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/17.png)
:::
### 4.2. Deploy Workloads 
:::note  Click Resource -> Workloads, Then click Deploy Button 
![18](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/18.png)
:::
#### 4.2.1 Information
:::note  
Name : XXX-frontend  
Docker Image  : harbor.XXX.com/XXX/XXX-frontend:1.0.513  
Workload Type : 1  
Namespace : ccm-prd  

Port Mapping  
Port Name : 80tcp803  
Publish the container port : 80  
Protocol : TCP  
As a : Layer-4 Load Balancer  
On listening port : 80  
![19](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/19.png)
:::
#### 4.2.2 Volumes
:::note Click Add Volume > Choose Use a Config Map
![20](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/20.png)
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
![21](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/21.png)
:::
#### 4.2.3. Labels & Annotations
:::note  Click Add Label
![22](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/22.png)
:::
:::note  
Key : app  
Value : XXX-frontend  
Key : workload.user.cattle.io/workloadselector  
Value : deployment-XXXX-frontend  
![23](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/23.png)
:::
:::note Click Add Annotation
![24](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/24.png)
:::
:::note 
Key : cattle.io/timestamp
![25](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/25.png)
:::
### 4.3. Manual Create Service
:::note Click Service Discovery > Add Record
![26](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/26.png)
:::
:::note 
Name : XXX-frontend-svc  
Namespace : XXX  
Choose The set of pods which match a selector  
Click +Add Selector  
Label : app  
Value : XXX-frontend  
![27](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/27.png)
:::
:::note 
As a : Cluster IP (Internal only)  
Published IP Addresses : Only ready endpoints  
![28](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/28.png)
:::
:::note 
Port Name : tcp80  
Publish the service port : 80  
Protocol : TCP  
Target Port : 80  

![29](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/29.png)
:::
### 4.4. Add Ingress
:::note Click Load Balancing, Add Ingress
![30](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/30.png)
:::
### 4.4.1. Information
:::note  
Name : XXX-frontend  
Namespace : XXX  
Choose Specify a hostname to use  
Request Host : XXX.k8sprd-XXX.com  
Click +Service  
Target : XXX-frontend-svc  <- This Target is Manual Create Service name.  
Port : 80  
![31](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/31.png)
:::
### 4.4.2. SSL/TLS Certificates
:::note  Use default ingress controller certificate
![32](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/32.png)
:::
### 4.4.3. Labels & Annotations
:::note Click Add Label
![33](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/33.png)
:::
:::note 
Key : cattle.io/creator  
Value : norman  
![34](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/34.png)
:::
:::note Click Add Annotation
![35](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/35.png)
:::
:::note 
Key : field.cattle.io/ingressState  
Value : {} 
![36](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/36.png)
:::

## 5. Keycloak
:::note Login Keycloak PRD
![37](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/37.png)
:::
:::note Click Clients > SmartPLM
![38](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/38.png)
:::
:::note Add URL to Valid Redirect URIs
![39](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/39.png)
:::

## 6. Enable SSL / TLS
:::note Open Git
![40](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/40.png)
:::
### 6.1. Generate a Private Key
:::note genrsa  -out  XXX.com.key
![41](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/41.png)
:::
### 6.2. Generate a CSR (Certificate Signing Reqeust)
:::note 
req -new -key XXX.com.key -out XXX.com.csr

Information :  
Country Name (2 letter code) [AU]:XXX  
State or Province Name (full name) [Some-State]:XXX  
Locality Name (eg, city) []:XXX 
Organization Name (eg, company) [Internet Widgits Pty Ltd]:XXX  
Organizational Unit Name (eg, section) []:XXX  
Common Name (e.g. server FQDN or YOUR name) []:XXX.com  
Email Address []:(Input an email address)

Please enter the following 'extra' attributes  
to be sent with your certificate request  
A challenge password []: (Please refer Administrator密碼 document)  
An optional company name []:XXX 

![42](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/42.png)
:::
### 6.3. Request a certificate
:::note Link to [XXX certificate sever]()

:::
:::note 
Copy & Paste the CSR contentMUST includes  ----BEGIN CERTIFICATE REQUEST----- &  -----END CERTIFICATE REQUEST-----  
Certificate Template : XXX Web Server  
Additional Attributes : san:dns=XXX.com  

:::
### 6.4. Download certificate
:::note Choose Base 64 encoded, click Download certificate

:::
### 6.5 Add certificate
:::note Click Resources > Secrets > Certificates > Add certificate

![43](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/46.png)
:::
:::note Click Resources > Secrets > Certificates > Add certificate

![44](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/47.png)
:::
### 6.6 Edit portal ingress
:::note Click Edit

![45](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/48.png)
:::
:::note Choose smartplm certificate 

![46](https://github.com/FRookie/My-Grocery-Store/blob/master/picture/49.png)
:::

