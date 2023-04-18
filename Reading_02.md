# **Cloud Security Principles and Frameworks**

+ **Relevance**
    + 

## [AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

+  **Questions**
    + **Explain the levels of abstraction in AWS to someone without a technical background.**
        + abstraction is the transfer of work from yourself to another company. This can be done in different levels.
        + The first level is the physical. At this level the company provides the hardware and you do the rest of the work. This level gives you the most control aside from configuring the specific hardware that is used. 
        + The second level is utilizing VM's or Virtual Machines. VM's are computers that are created inside of other computers. This level allows you to operate multiple operating systems at once on one computer. You can have a VM for saving all your files, and performing other tasks for you.
        + The third layer is the container level. 
        + The fourth layer is the function level. The function level allows you to give instructions and that computer will manage and execute those instructions while taking care of all the complicated stuff. You can even set triggers for your function to run whenever another computer you have has a specific event occur.
    + **What are the control plane and data plane responsible for in container abstraction?**
        + Control Plane: "Exposees the API and interface to define, deploy, and lifecycle containers."
        + Data Plane: "Responsible for providing capacity (CPU/Memory/Network/Storage)."
        
     + **Where does AWS Lambda fall in the layers of abstraction and what makes it so special?**
        +  Lambda is an environment that takes the customers code and does the rest of the work as far as scaling goes. 
        + It is special because of it's event-driven model. You can trigger Lambda's function off of events in other AWS services.
     

    
## **Things I want to know more about**
+ I don't really understand containers, and want to learn more about them.