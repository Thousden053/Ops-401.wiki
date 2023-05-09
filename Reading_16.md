# **Cloud Identity and Access Management (IAM) with AWS**



## [Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

+  **Questions**
    + **What were the three commands used for the attack?**
        + Get Credentials 
        + List Buckets
        + Download Files
    + **What misconfiguration of AWS components allowed the attacker to access sensitive data?**
        + "The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance / ECS task *metadata* using Server-side Request Forgery(SSRF) and  call the metadata service endpoint using http://169.254.169.254/iam/security-credentials command The end point must have returned a role(accordingtotheindictment‘*****-WAF-Role’)"
        + 
        
     + **What are two of the AWS Governance practices that could have prevented such attack?**
        +  # 3 and #7
        + 
   
    
## **Things I want to know more about**
+ 