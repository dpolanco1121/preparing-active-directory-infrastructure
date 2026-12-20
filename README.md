<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo">
</p>

A step-by-step guide on how to create and prepare an Active Directory Infrastructure in Azure. We are going to manage accounts, passwords, permmisions,etc.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How to Deploy on-premises Active Directory within Azure Compute](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 11 Pro (25H2)

<h2>Steps For Active Directory And Infrastructure</h2>

- Set up a Domain Controller virtual machine in Azure
- Set up a client Virtual machine
- Ping client to domain control to confirm connection
- Confirm client has succeeded in adopting the domain controller's private IP address under DNS server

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

<h2>Creating A Domain Control Virtual Machine</h2>
<p>
  <img width="908" height="1028" alt="Screenshot 2026-12-19 223458" src="https://github.com/user-attachments/assets/9f057d12-f71e-4fe5-a24d-ee8f9097efea" />

   We will create a new virtual machine and name is "dc-1". This will also place this "Active-Directory-Lab" resource group. For the image category, we will be using "Windows Server 2022".  

<img width="978" height="1042" alt="Screenshot 2026-12-19 225119" src="https://github.com/user-attachments/assets/8d221992-06f2-469c-b7c3-03bb50ac5f7c" />


<p> We will now head to the Networking category and make sure the virtual network is set to our newly added "active-directory-vnet". Once all that is done, we will click on Review + Create.
</p>

<img width="978" height="1042" alt="Screenshot 2026-12-19 231444" src="https://github.com/user-attachments/assets/c0101b5f-d68c-4dfa-96c7-97a8a5cffb48" />
We will set our Domain Controller's NIC(Network Interface Card) Private IP address to be static. the reason being is for our client to receive the dc-1's Private IP address. We are configuring our dc-1 to also be a DNS server. We'll click on the NIC settings

<img width="978" height="1042" alt="Screenshot 2026-12-19 231940" src="https://github.com/user-attachments/assets/29ce07a6-13f3-451d-b794-7d6fab6b56b3" />
Click on ipconfig1

<img width="978" height="1042" alt="Screenshot 2026-12-19 232148" src="https://github.com/user-attachments/assets/7231b7dc-14fc-40ff-8e4c-dff42036c31b" />
Now we will set the Private IP address to be static. dc-1 private IP address in  10.0.1.4
<br />

<h2>Creating a Client Virtual Machine</h2>
<p>
<img width="978" height="984" alt="Screenshot 2026-12-19 230304" src="https://github.com/user-attachments/assets/9f38406f-de0d-49bd-a2af-78939b6de657" />
</p> We will create a new virtual machine and name is "client-1". This will also place this "Active-Directory-Lab" resource group. For the image category, we will be using "Windows 11 Pro".
<p>
 <img width="978" height="1042" alt="Screenshot 2026-12-19 230406" src="https://github.com/user-attachments/assets/6608f1dc-fd3b-40a8-beb9-6cfbc4b1d183" />
</p>
  We will now go into the Networking category and make sure we set our virtual network to "active-directory-vent".  Once all that is done, we will click on Review + Create.
<br />

<h2>Log Into dc-1 To Disable The Windows Firewall To Test Connectivity Between dc-1 And client-1
<p>
<img width="1236" height="1042" alt="Screenshot 2026-12-19 232624" src="https://github.com/user-attachments/assets/77a731e2-010f-4d89-8804-c258f527f617" />

</p>
<p>
We will need dc-1's public IP address to remote login.
</p>
<br />

<p>
<img width="960" height="600" alt="Screenshot 2026-12-19 233458" src="https://github.com/user-attachments/assets/513af3a3-65a3-4b40-884b-494894556610" />

</p>
<p>
Once logged in, we will right click the windows start menu, click run and type wf.msc to access Windows Firewall.
</p>
<br />

<p>
<img width="960" height="600" alt="Screenshot 2026-12-19 233926" src="https://github.com/user-attachments/assets/e2fe54c8-daca-4379-ad7b-381340b6c39d" />

</p>
<p>
Once the Windows Firewall window pop-up, look for and click on "Windows Defender Firewall Properties".
</p>
<br />

<p>
<img width="960" height="600" alt="Screenshot 2026-12-19 234300" src="https://github.com/user-attachments/assets/cc0e7f7e-074f-48bd-b21b-1b08620e6807" />

</p>
<p>
In properties, we will make sure to set the "Firewall State" to off on Domain Profile, Private Profile, and Public Profile. Once done, click apply, then ok.
</p>
<br />

<h2>Set Client-1's DNS settings to dc-1's Private IP address</h2>

<p><img width="1236" height="1042" alt="Screenshot 2026-12-19 235219" src="https://github.com/user-attachments/assets/2129ef7b-4682-4a98-855c-30fcdc0261b5" />

</p>
<p>
In Azure, we go go to client 1's Network Settings. click of on client-1's virtual NIC
</p>
<br />

<p>
<img width="1236" height="1042" alt="Screenshot 2026-12-19 235725" src="https://github.com/user-attachments/assets/3a5e15a7-582f-479f-a349-d8daa01df846" />

</p>
<p>
in the NIC setting, we well click the DNS server. On DNS server, we will select custom and add the Domain controller(dc-1)' Private IP Address 10.0.1.4. Will click apply.
</p>
<br />

<p>
<img width="942" height="1042" alt="Screenshot 2026-12-20 000152" src="https://github.com/user-attachments/assets/e5d4d358-3be2-464c-a984-0933ea18a95a" />

</p>
<p>
We will need to restart client-1 virtual machine, so the updated DNS setting is applied
</p>
<br />

<h2>Log Into Client-1 And Ping dc-1's Private IP Address</h2>
<p>
<img width="306" height="186" alt="Screenshot 2026-12-20 001018" src="https://github.com/user-attachments/assets/640dcf5f-04e9-4bce-9191-9717ae6230af" />

</p>
<p>
Once the client-1's virtual machine restarts, we will now log back in and attempt using it public IP address to ping dc-1's private IP address and ensure the ping is successful.
<br />

<p><img width="960" height="604" alt="Screenshot 2026-12-20 001420" src="https://github.com/user-attachments/assets/809d9124-79ba-4fb5-99fa-b8a8b08ec65e" />

</p>
<p>D
Once logged in, we will open power shell.
<br />

<p>
<img width="960" height="600" alt="Screenshot 2026-12-20 001711" src="https://github.com/user-attachments/assets/9f8a6e98-b55c-4198-99f6-b383cdf4c160" />

</p>
<p>
 In Power shell, we will type the command prompt "ping 10.0.1.4" and press enter. The ping from client-1 to dc-1 has succeeded.
<br />

</h2>Make Sure client-1 is using dc-1 As The DNSS Server</h2>

<p>
<img width="960" height="600" alt="Screenshot 2026-12-20 002620" src="https://github.com/user-attachments/assets/cf580482-677b-44bc-afe5-6caac1bd8085" />

</p>
<p>
In Power shell, we will use the command prompt "ipconfig /all". The results show dc-1's Private IP address under DNS servers. The Active Directory Infrastructure is now complete.
</p>
<br />
