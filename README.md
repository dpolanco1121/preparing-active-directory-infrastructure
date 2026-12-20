<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo">
</p>

a step-by-step guide on how to create and prepare an Active Directory Infrastructure in Azure. We are going to manage accounts, passwords, permmisions,etc.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How to Deploy on-premises Active Directory within Azure Compute](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>Steps for Active Directory and Infrastructure</h2>

- Set up a Domain Controller virtual machine in Azure
- Set up a client Virtual machine
- ping client to domain control to confirm connection
- Step 4

<h2>Create a Resource Group

<p>
<img width="979" height="997" alt="Screenshot 2026-12-19 221557 - Copy" src="https://github.com/user-attachments/assets/390717aa-fa43-4670-9ab9-5bb7e8edd5cb" />


</p>
<p>
Creating a resource group will help organize to keep the resource we will be creating later to be placed in the same group. This resource group is going to be name "Active-Directory-Lab".
</p>
<br />
<h2>Create a Vnet
<p>
<img width="908" height="970" alt="Screenshot 2026-12-19 222704" src="https://github.com/user-attachments/assets/b836ae51-b1f4-4081-8697-0de7c6427f21" />

</p>
<p>
Now we will create Vnet for a secure communication, internet, and on-premise network for our virtual machine that we will be creating.
</p>
<br />

<h2>Creating a Domain Control virtual macine
<p>
  <img width="908" height="1028" alt="Screenshot 2026-12-19 223458" src="https://github.com/user-attachments/assets/9f057d12-f71e-4fe5-a24d-ee8f9097efea" />

   We will create a new virtual machine and name is "dc-1". for the image category, we will be musing "windows server2022".

<img width="978" height="1042" alt="Screenshot 2026-12-19 225119" src="https://github.com/user-attachments/assets/8d221992-06f2-469c-b7c3-03bb50ac5f7c" />


<p> We will now head to the Networking category and make sure the virtual network is set to our newly added "active-directory-vnet". Once all that is done, we will click on Review + Create and move on to the next step
</p>
<br />
