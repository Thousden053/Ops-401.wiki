# **Pass the Hash with Mimikatz**



## [What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

+  **Questions**
    + **Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.**
        + Pass-the-Hash (PtH): Mimikatz can extract hashed credentials, such as NTLM hashes, from memory and reuse them without needing to know the original plaintext password.

        + Pass-the-Ticket (PtT): This technique allows Mimikatz to steal Kerberos tickets from memory, which are used for authentication in Windows domains. By extracting these tickets, attackers can gain unauthorized access to resources without needing the user's password.

        + Over-Pass-the-Hash: This technique extends the capabilities of PtH by enabling attackers to escalate privileges and impersonate other users or accounts, even if they do not have their passwords.

        + Golden Ticket: With this technique, Mimikatz can forge a Kerberos "Golden Ticket" by extracting the necessary information from a domain controller. This ticket allows attackers to impersonate any user and gain unrestricted access to domain resources.

        + Silver Ticket: Similar to the Golden Ticket attack, the Silver Ticket attack involves forging a Kerberos ticket, but instead of targeting the domain controller, it targets a specific service within the domain. Attackers can then impersonate that service and access resources associated with it.

        + DCSync: This technique allows Mimikatz to simulate a domain controller and request password hashes for all domain user accounts from other domain controllers. It can extract these password hashes, even from accounts with higher privileges, such as the domain administrator.


        + 
    + **What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.**
        + Two mitigations against Mimikatz attacks are implementing Credential Guard, which protects credentials by isolating and securing the Local Security Authority process, and enforcing the principle of least privilege, which limits the impact of compromised credentials by granting minimal privileges to users.
        + 
        
 

    
## **Things I want to know more about**
+ 