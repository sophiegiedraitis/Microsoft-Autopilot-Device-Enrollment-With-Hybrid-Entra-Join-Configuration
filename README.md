<h1>Windows Autopilot Deployment with Microsoft Entra Hybrid Join and Intune<h1></h1>

<img width="756" height="313" alt="2" src="https://github.com/user-attachments/assets/7cbad2c1-5809-4c7d-9aa3-66b5f491d17e" />


<h2>Project Overview</h2>

<p></p>In this lab, we configured a hybrid identity environment by integrating on-premises Active Directory Domain Services (AD DS) with Microsoft Entra ID using Microsoft Entra Connect Sync. We then configured Windows Autopilot and Microsoft Intune to automate device provisioning, enrollment, and domain joining through the Windows Out-of-Box Experience (OOBE). This includes configuring the Intune Connector for Active Directory, delegating organizational unit (OU) permissions, and deploying Autopilot and Domain Join configuration profiles.<p>

<h2>Lab Objectives</h2>

<ul>
  <li>Configured a hybrid identity environment.</li>
  <li>Synchronized on-premises identities with Microsoft Entra ID.</li>
  <li>Configured the Intune Connector for Active Directory.</li>
  <li>Configured managed service account permissions and OU delegation.</li>
  <li>Registered devices with Windows Autopilot.</li>
  <li>Configured automatic MDM enrollment.</li>
  <li>Deployed a user-driven Microsoft Entra hybrid join profile.</li>
  <li>Troubleshooted and validated device enrollment.</li>
</ul>

<h2>Technologies and Tools Used</h2>

  <ul>
  <li>VMware Workstation Pro</li>
  <li>Windows Server</li>
  <li>Windows 11</li>
  <li>Active Directory Domain Services (AD DS)</li>
  <li>Domain Name System (DNS)</li>
  <li>Microsoft Entra ID</li>
  <li>Microsoft Entra Connect Sync</li>
  <li>Microsoft Intune</li>
  <li>Windows Autopilot</li>
  <li>PowerShell</li>
</ul>

<h2>Lab Environment</h2>

<table>
  <tr>
    <th>Device</th>
    <th>Role</th>
    <th>Environment</th>
  </tr>
  <tr>
    <td>DC1</td>
    <td>Domain Controller, AD DS and DNS</td>
    <td>Virtual Machine</td>
  </tr>
  <tr>
    <td>SYNC1</td>
    <td>Intune Connector for Active Directory</td>
    <td>Virtual Machine</td>
  </tr>
  <tr>
    <td>Lenovo Desktop</td>
    <td>Autopilot Enrollment Device</td>
    <td>Physical Device</td>
  </tr>
  <tr>
    <td>Host Laptop</td>
    <td>VMware Workstation Host</td>
    <td>Physical Device</td>
  </tr>
</table>


<h2>Prerequisites</h2>

<ul>
  <li>Microsoft Entra tenant</li>
  <li>Microsoft Intune licensing</li>
  <li>Microsoft Entra ID P1 or P2 licensing</li>
  <li>Supported Windows 11 edition</li>
  <li>On-premises Active Directory environment</li>
  <li>Two Windows 11 servers: one domain server (DC1) to host Entra Connect and another server (Sync1) to host the Intune Connector. The Sync1 server is domain-joined to DC1.
  <li>Internet and domain controller connectivity</li>
  <1i> A physical device to enroll into Autopilot (in this lab I am using a Lenovo Desktop)
</ul>


<h2>Autopilot Enrollment Workflow</h2>

<h3>1. Device Registration and Profile Assignment</h3>

<p>
The device's hardware hash is collected and imported into Windows
Autopilot. Once registered, the device is automatically added to
a dynamic security group in Microsoft Entra ID based on its
configured membership rule.
</p>

<p>
The dynamic security group is targeted by the Autopilot deployment
profile, Domain Join configuration profile, and applicable Intune
configuration policies.
</p>

<h3>2. Windows Out-of-Box Experience (OOBE)</h3>

<p>
During OOBE, the device establishes an internet connection and
communicates with the Windows Autopilot deployment service.
The service identifies the registered device and delivers its
assigned Autopilot deployment profile.
</p>

<h3>3. User Authentication and Intune Enrollment</h3>

<p>
The user authenticates using their Microsoft Entra ID credentials.
Provided that the appropriate licensing and automatic enrollment
settings are configured, the device enrolls into Microsoft Intune
and begins receiving assigned configuration policies.
</p>

<h3>4. Offline Domain Join Request</h3>

<p>
The Domain Join configuration profile specifies the on-premises
domain name, computer naming prefix, and destination Organizational
Unit (OU). Microsoft Intune generates an Offline Domain Join
(ODJ) request based on this configuration.
</p>

<h3>5. Active Directory Computer Object Creation</h3>

<p>
The Intune Connector for Active Directory, installed on SYNC1,
retrieves the ODJ request from Intune. The connector operates
under a Managed Service Account (MSA) with delegated permissions
to create computer objects within the designated OU.
</p>

<p>
The connector communicates with the domain controller, DC1,
and creates the corresponding computer object in Active Directory.
</p>

<h3>6. Offline Domain Join Completion</h3>

<p>
The Intune Connector generates an Offline Domain Join blob and
returns it to Microsoft Intune. Intune delivers the blob to the
device, which applies the domain join information and restarts
to complete the on-premises domain join.
</p>

<h3>7. Microsoft Entra Hybrid Join</h3>

<p>
Microsoft Entra Connect Sync synchronizes the on-premises computer
object to Microsoft Entra ID, provided that the destination OU is
within the configured synchronization scope.
</p>

<p>
The device subsequently completes its registration with Microsoft
Entra ID, establishing its hybrid-joined identity.
</p>

<h3>8. User Sign-In and Device Management</h3>

<p>
The user signs into Windows using their on-premises Active
Directory credentials. The device requires connectivity to a
domain controller for initial domain authentication.
</p>

<p>
Microsoft Intune continues managing the device through assigned
applications, configuration profiles, compliance policies,
and endpoint security policies.
</p>


<h2>Phase 1 - Configuring the Virtual Network Environment</h2>

<p>
In this lab, we will need to put all of our virtual devices into bridge mode. Bridge mode will allow our virtual devices to communicate with the desktop we are enrolling into our Autopilot configuration and Intune. Once our device receives our Autopilot device configurations, it needs to be able to communicate with the Intune Connector and Entra Connect services hosted on the server to its computer object can be placed in our domain server.
</p>

<h2> Configuring Our VMs for Bridge Mode</h2>

<p> Within VMware Workstation Pro, go to Edit> Virtual Network Editor  and configure the default virtual switch that is used for bridge mode (vMnet0) to be connected to our host machines Wifi Adapter. Then within VMware Workstation Player, go into the settings for the VM and configure a custom network configuration setting to use VMnet0</p>

<img width="612" height="545" alt="Screenshot 2026-12-13 181137" src="https://github.com/user-attachments/assets/c18d0719-c4c2-4cb4-ba13-83caaf961614" />
<img width="778" height="695" alt="Screenshot 2026-12-13 181716" src="https://github.com/user-attachments/assets/fc219e83-fed1-4d36-9eff-8807d3b2fa47" />

<p> Wer are now going to install the Vmware Bridge Protocol on our host machine. This will allow the virtual switch VMnet0 to bridge a virtual machine’s network adapter directly to a physical NIC, allowing the VM to obtain an IP on the same LAN as the host. On the host machine, go to ncpa.cpl and click on install and follow the instructions. </p>

<img width="406" height="475" alt="Screenshot 2026-12-13 182154" src="https://github.com/user-attachments/assets/ea524769-75ff-4651-837d-247cb3ffaf7a" />


<h2> Modifying the Networks DHCP Scope So We Can Assign a Static IP Address</h2>

<p>In this lab, we are going to assign the DC1 domain server a static IP address now that it's configured under bridge mode. In the web browser, we navigated to the default gateway through its IP address (https://10.0.0.1) and logged in. Then under the Gateway tab, go to the local IP network section and note the DHCP scope. The DHCP scope was changed to end in 10.x.x.199. We can then assign the DC1 server to be 10.0.0.200 and the Sync1 server 10.0.0.201. This is to ensure that the servers don't end up having the IP address of another device whose IP address was assigned by the DHCP server.</p>

<img width="881" height="511" alt="image (11)" src="https://github.com/user-attachments/assets/4396adfb-1aa0-49f9-aa71-1ba4eb845b7f" />

<h2> Confirming Connectivity Between the VMs and Our Host Network</h2>

<p> To test the connectivity between our VMs and the host device, we first need to allow our VMs to be able to ping the host device. This means allowing inbound IPv4 traffic into the host device. To do this, we can go to wf.msc to open up the firewall settings and then allow  </p>

<img width="1188" height="810" alt="Screenshot 2026-12-13 184558" src="https://github.com/user-attachments/assets/b65f8fdc-aa28-4096-b7c5-ad588c9c196c" />

<p>This is our network right now. On each VM, we will then ping the host machine's IP address as well as the Lenovo desktop's IP address to confirm that they can be reached. The host machine and desktop should also be able to ping the vms</p>

<img width="628" height="203" alt="Screenshot 2026-12-13 184653" src="https://github.com/user-attachments/assets/4f0cb532-20e9-48a0-b741-3f7bfa3e6b59" />

<h2> Active Directory Infrastructure Configuration</h2>

<p>
The preferred DNS server on SYNC1 was configured to point
to the static IP address of DC1, which hosts both Active
Directory Domain Services (AD DS) and DNS.
</p>

<p>
This allows SYNC1 to query internal DNS records, including
Service Location (SRV) records, to discover the domain
controller and locate the Active Directory services required
to join and communicate with the domain.
</p>

<h2>Creating the Autopilot Device Organizational Unit</h2>

<p> On the DC1 server, the OU can be created that will be the group that device objects are enrolled into once they are configured and enrolled in Autopilot</p>
<img width="620" height="373" alt="autopilot_device_group" src="https://github.com/user-attachments/assets/56fc4aea-214d-468b-9fb7-d7541e3eff68" />


<h2> Configuring Microsoft Entra Connect and Hybrid Identity Configuration</h2>

<p> On the DC1 server we are installing Entra Connect. Entra Connect will allow password synchronization between user accounts in ADUC and Entra. Once Entra is installed, navigate to Hybrid Microsoft Entra Join < SCP amd then log in using your Entra admin account credentials to set up the Service Connection Point</p>

<img width="861" height="558" alt="image (12)" src="https://github.com/user-attachments/assets/69eb630a-0b00-420e-ac91-29506f6d382a" />

<h2>Creating Test User Groups In ADUC</h2>

<p>
Once Entra Connect has been installed and configured, user accounts created in ADUC should now sync over to Entra. Test user accounts were created in Active Directory Users and
Computers (ADUC) to simulate employee identities within an
enterprise environment. These accounts were placed within the
Employees Organizational Unit (OU) to logically organize and
manage user objects.
</p>

<p>
The purpose of creating these accounts is to validate directory
synchronization between on-premises Active Directory and Microsoft
Entra ID using Microsoft Entra Connect Sync.
</p>

<p>
Once synchronized, the test users can be assigned the appropriate
Microsoft Intune licenses and included in the automatic MDM
enrollment scope to facilitate user-driven Windows Autopilot
enrollment.
</p>

<p>
These accounts will also be used to validate on-premises domain
authentication following the Microsoft Entra hybrid join process.
</p>

<blockquote>
The User Principal Name (UPN) suffix was configured to match a
verified domain in Microsoft Entra ID, allowing users to maintain
a consistent sign-in identity across on-premises and cloud
environments.
</blockquote>

<p> To do this in the DC1 server type, run and then go to domain.msc. Then right-click on Active Directory Domains and Trusts and go to Properties and put in the UPN (in this case it's cloudlab9019.onmicrosoft.com)
</p>

<img width="1520" height="437" alt="users" src="https://github.com/user-attachments/assets/313705d8-f725-496f-a1a5-3516586e0718" />

<h2>Microsoft Intune Licensing and Automatic MDM Enrollment</h2>

<p>To configure the Intune Connector for Active Directory, the administrator must have an assigned Microsoft Intune license and the Intune Administrator role.</p>

<p>For user-driven Windows Autopilot deployment with Microsoft Entra hybrid join, the enrolling user requires Microsoft Entra ID P1 or higher and Microsoft Intune Plan 1 or higher. These licensing requirements can be satisfied through Microsoft 365 Business Premium, Microsoft 365 E3, or Enterprise Mobility + Security (EMS) E3.</p>

<p><p>Automatic MDM enrollment must be enabled in Microsoft
Entra ID to allow eligible devices to automatically enroll
in Microsoft Intune during Windows Autopilot provisioning.
The MDM user scope determines which authenticated users
are eligible for automatic enrollment, allowing Intune to
manage devices and deploy configuration profiles,
compliance policies, security settings, and applications.</p> </p>

<img width="1612" height="877" alt="Screenshot 2026-12-14 210408" src="https://github.com/user-attachments/assets/2c92cd26-06b0-40b3-be78-98b6082ee847" />

<h2> Intune Connector For Active Directory Configuration</h2>

<p> We are now going to install Intune Connector on the Sync1 server. Once the device authenticates using the user's Microsoft Entra ID during the OOBE provisioning, the device then enrolls in Intune. Intune then communicates with Intune Connector requesting an offline domain join blob (ODJ) that the device can use to be joined to the domain without manual provisioning. Once you download Intune Connector, click on configure and sign in using a account that has a Intune Administrator role assigned to it as well as a assigned Microsoft Intune license. You will also need to be signed into the Sync1 server under the domain admin account</p>

<img width="867" height="597" alt="image (13)" src="https://github.com/user-attachments/assets/0f1b4483-31ff-4eb5-8f40-2dee231b3c5a" />

< p> Once signed in, select "configure managed service account." The MSA is the account that Intune Connector uses to create computer objects within the domain server</p>

<img width="880" height="642" alt="image (14)" src="https://github.com/user-attachments/assets/a67bab52-6801-4734-8743-e84cc099e408" />

<p>Once the MSA is configured in Intune Connector, if you go back into the domain server you will see the MSA listed under the MSA folder</p>

<img width="880" height="642" alt="image (14)" src="https://github.com/user-attachments/assets/0a5a139b-80de-44f2-a62e-de7e83dc64e9" />

<p>We can then go into the Intune portal and then go to Device < Enrollment < Intune Connector for Active Directory and see that the connector has been installed under the Sync1 server.</p>

<img width="1475" height="660" alt="image (18)" src="https://github.com/user-attachments/assets/1c3d89ba-dc16-44f9-8958-6c27f622b6c9" />

<h2>Managed Service Account and OU Permission Delegation</h2>

<p>Inorder for the MSA to be able to create computer objects within the designated organizational unit, we need to assign the account read and write permissions to the OU that our device is going to enroll into. To do this, we are going to create a security account in ADUC, add the MSA to the security account through PowerShell, and then add the security account to the OU with the correct permissions. After we run the command, you can go ahead and check that the MSA is added to the security group. </p>

<img width="1095" height="302" alt="image (19)" src="https://github.com/user-attachments/assets/4ab45083-5e4d-4d38-b9bd-adec894691fe" />

<img width="496" height="471" alt="image (21)" src="https://github.com/user-attachments/assets/1f3539ae-1c77-4062-9bd9-d953658ebe2d" />

<p>When delegating read and write permissions to the MSA account, select Special Permissions; when delegating permissions, there should be an option to read and write to the computer account.
</p>

<h2>Retrieving the Organizational Unit's Distinguished Name</h2>

<p>
On DC1, I enabled Advanced Features within Active Directory Users and
Computers (ADUC) and navigated to the Attribute Editor tab within the
properties of the Autopilot Devices OU. I copied the distinguishedName
attribute to use in the Intune Connector configuration.
</p>


<h2>Configuring the ODJ Connector Enrollment Wizard</h2>

<p>
On Sync1, I opened Notepad as an administrator and navigated to the OU and go to properties and then go to Attribute Editor and copy over where it says distinguishedname.
</p>

  <img width="445" height="552" alt="image (22)" src="https://github.com/user-attachments/assets/272f746f-437d-45d3-8764-867da7bffc5b" />

<pre><code>C:\Program Files\Microsoft Intune\ODJConnector\ODJConnectorEnrollmentWizard\ODJConnectorEnrollmentWizard.exe.config</code></pre>

<p>
Offline Domain Join (ODJ) is a Windows feature that allows a
device to join an on-premises Active Directory domain without
requiring direct communication with a domain controller when
the domain join information is applied.
</p>

<p>
During Windows Autopilot Hybrid Microsoft Entra Join, the
Intune Connector for Active Directory retrieves an Offline
Domain Join request from Microsoft Intune. The connector uses
its Managed Service Account (MSA) to create a computer object
within Active Directory and generate an Offline Domain Join
blob, which is returned to Intune and delivered to the device.
</p>

<h3>Specifying the Organizational Unit (OU)</h3>

<p>
Since a dedicated Organizational Unit named Autopilot Devices
was created for Autopilot-enrolled devices, the ODJ Connector
Enrollment Wizard configuration file was modified on Sync1
to specify the distinguished name of the destination OU.
</p>

<p>
The following configuration file was opened using Notepad
with administrative privileges.
</p>

<pre><code>C:\Program Files\Microsoft Intune\ODJConnector\ODJConnectorEnrollmentWizard\ODJConnectorEnrollmentWizard.exe.config</code></pre>

<p>
Within the appSettings section, the
OrganizationalUnitsUsedForOfflineDomainJoin key was updated
to include the distinguished name of the Autopilot Devices OU.
</p>

<pre><code>&lt;add key="OrganizationalUnitsUsedForOfflineDomainJoin"
value="OU=Autopilot Devices,DC=sgiedraitis,DC=lab" /&gt;</code></pre>

<p>
The distinguished name specified in this configuration file
must match the Organizational Unit configured within the
Microsoft Intune Domain Join configuration profile.
</p>

<p>
After saving the configuration file, the Intune Connector
Enrollment Wizard was reopened and Configure Managed Service
Account was selected to configure the necessary permissions
for the MSA to create computer objects within the designated OU.
</p>

<p>
This configuration allows the connector to provision computer
accounts within the designated Organizational Unit during
Windows Autopilot Hybrid Microsoft Entra Join.
</p>

<img width="1407" height="645" alt="OU" src="https://github.com/user-attachments/assets/8874ab09-c091-4afb-9b51-b41643c0a1ac" />


<h2>Windows Autopilot Device Registration</h2>

<p> We are now going to configure our dynamic group to which we will upload our Lenovo laptop. We are creating a dynamic membership type since devices can be automatically uploaded to the group because we want the device to automatically become a member of the groups we assign it to regardless of the user that is signing in.</p>


<img width="1886" height="670" alt="Dynamic_Membership_Group" src="https://github.com/user-attachments/assets/a18da25d-cb45-4870-b682-08bda0e06546" />

<h3>Creating the Dynamic Group</h3>

<p>This dynamic membership rule instructs Microsoft Entra ID to automatically add any device containing a Zero Touch Deployment Identifier (ZTDId) to the security group, indicating that the device has been registered with Windows Autopilot. </p>

<h3>Creating the Domain Join Profile</h3>
<p>We are now going to proceed with creating the domain join profile. The Domain Join configuration profile specifies which on-premises Active Directory domain the device should join, which Organizational Unit (OU) its computer object should be created in, and how the computer should be named.</p>

<img width="897" height="460" alt="domain_join_profile" src="https://github.com/user-attachments/assets/64a99862-7bbf-489e-ab8a-c3f29e705fe0" />

<p>Once that group is created, we assign the dynamic group as a member of the domain profile so that the Lenovo device, when enrolled in the dynamic group, will receive the configurations of the domain join profile.</p>

<h3>Creating the Autopilot Deployment Profile</h3>

<p>The Autopilot deployment profile specifies how a device should be configured during the Windows Out-of-Box Experience (OOBE), how it should join your organization's environment, and what setup steps the user should experience. Essentially, it tells Windows how to behave when the device is powered on for the first time or after a reset. Similar to the domain join profile, we are assigning the dynamic group (Autopilot-Devices) to the Autopilot profile membership group </p>

<img width="775" height="785" alt="autopilot_profile" src="https://github.com/user-attachments/assets/173a09fc-dddf-4f29-9401-c4ae279d4094" />

<h3>Uploading the Hardware Hash To Intune</h3>

<p>Now we are going to go ahead and upload the Lenovo desktop's hardware hash into Intune. Once it enrolls in Intune, the device will then be assigned to the dynamic group. Then, once the user authenticates to the laptop using their Entra ID, it will be assigned to its domain join group and Autopilot group. On the desktop, we opened PowerShell as admin and entered the following command. The command creates a folder called HWID under the C drive and then creates a file called AutopilotHWID.csv, which we will then upload to Intune under Devices < Enrollment < Windows Autopilot Devices </p>

<img width="985" height="542" alt="image (23)" src="https://github.com/user-attachments/assets/f8cc28ff-a59a-470d-b135-e0d88bcd9d69" />
<img width="1881" height="505" alt="autopilot enrollment" src="https://github.com/user-attachments/assets/ad32d6ea-63c6-47ce-a11d-1b72ae10d2ee" />
<p>Once the device has been enrolled, it should say assigned under its profile status.</p>

<img width="1593" height="753" alt="Screenshot 2026-12-26 132448" src="https://github.com/user-attachments/assets/b52424aa-7430-4004-8c51-e1c672e57453" />
<p><Also confirm within the dynamic group that you can now see the desktop as a group member</p>

<h3>Configuring the Enrollment Status Page</h3>  

<p>We will now configure the ESP (enrollment status page). When the user authenticates to Entra, the device will go into its OOBE (out-of-box experience) as it goes through the process of enrolling itself into Intune and receiving its configuration groups for its computer object to then be created in ADUC. Below is the configuration settings that we have set for our OOBE.</p>

<img width="996" height="723" alt="ESP" src="https://github.com/user-attachments/assets/4520ac5d-3c27-4acb-9911-1a9cbaf66834" />

<h3>Windows Autopilot Deployment and OOBE Configuration</h3>

<h4>Resetting the Physical Lenovo Desktop</h4>

<p>After verifying that the Lenovo desktop was registered with Windows Autopilot and had received its assigned deployment profile, I reset the device to initiate the Windows Out-of-Box Experience (OOBE).

1. Navigate to Settings → System → Recovery.
2. Select Reset PC.
3. Select Remove everything to perform a clean reset of the lab device.
4. Select the preferred Windows reinstallation method.
5. Confirm the reset and allow Windows to reinstall.
6. Wait for the device to boot into OOBE.
Purpose: Return the device to its initial setup state while retaining its cloud-based Windows Autopilot registration.</p>

<h4>Establishing Wireless Network Connectivity During OOBE </h4>

<p>Once the device entered OOBE, I established network connectivity to allow communication with Microsoft cloud services and the on-premises domain controller.
1. Select the appropriate country or region.
2. Select the keyboard layout.
3. Connect to the wireless network.
4. Enter the wireless network credentials.
Both DC1 and SYNC1 were configured using VMware's bridged networking mode, allowing the physical Lenovo desktop and virtual servers to communicate over the same local network.</p>

<h4>Identifying the Active Network Adapter Using PowerShell</h4>
<p>During OOBE, I opened Command Prompt using the following keyboard shortcut.

Shift + F10

I then launched PowerShell.Through the command line, I type powershell and then the following command to get the network adapters. Since the name of the adapter is "Wi-fi", that is the name of the Interface Alias we are going to use in our second command seen below. </p>

<p>Get-NetAdapter</p>

<p>Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ServerAddresses "10.0.0.200"</p>

<p> By default, the Lenovo desktop received its network configuration through DHCP. To enable internal Active Directory name resolution, I manually configured the wireless adapter to use DC1 as its DNS server. Once the command was run I then ran the command ipconfig/all to see the network configuration and confirm that the device's DNS server is now the IP address of DC1. </p>

<p>ipconfig /all</p>

<h4>Verifying Internal and External DNS Resolution</h4>
<p></p>Before proceeding with authentication, I verified connectivity and DNS resolution for both internal and external resources.</p>

<p>ping 10.0.0.200     Command to confirm communication with the DC1 server </p>

<p>nslookup sgiedraitis.lab   Command to confirm DNS resolution with the AD domain server</p>

<p>nslookup google.com</p> Command to confirm successful external DNS resolution</p>

<p>Test-NetConnection login.microsoftonline.com -Port 443  Command to confirm Microsoft cloud connectivity. The connectivity is successful if the result says True.</p>

<p> After completing network validation, I exited PowerShell and Command Prompt to resume OOBE with the command "exit".</p>

<h4>Authenticating Using Microsoft Entra Credentials</h4>

<p> Once network connectivity was established and the Autopilot deployment profile was retrieved, Windows presented the organization's sign-in experience.
1. Enter the synchronized user's Microsoft Entra ID User Principal Name (UPN).
2. Enter the associated password.
3. Complete multifactor authentication if prompted.
4. Allow Windows to initiate automatic Intune enrollment.
The user account had previously been created in on-premises Active Directory and synchronized to Microsoft Entra ID through Microsoft Entra Connect Sync.

The account was also assigned the appropriate licensing and included within the configured MDM user scope.</p>

<h4> Monitoring the Offline Domain Join Process</h4>

<p>Following authentication and initial Intune enrollment, the device received the assigned Domain Join configuration profile.

The Offline Domain Join (ODJ) process was initiated through the Intune Connector for Active Directory installed on SYNC1.</p>
<img width="451" height="556" alt="Screenshot 2026-12-26 144302" src="https://github.com/user-attachments/assets/99bf0828-d6e5-4d7e-8116-dc184827b2a3" />

<h4>Verify Computer Object Creation On DC1</h4>

<p> On DC1, I opened Active Directory Users and Computers through the Run command of dsa.msc. I then went into the Computer Objects Group that I initially set up for devices to be enrolled through Intune and confirmed that the Lenovo Desktop device showed up there.</p>

<img width="1432" height="658" alt="autopilot3" src="https://github.com/user-attachments/assets/a266f9e0-1904-4e90-b7c1-6684e5e9092c" />

<h4> Monitor the Intune Connector on SYNC1</h4>

<p> On SYNC1, open Event Viewer. This can be accessed through the Run command of eventvwr.msc. Then you can go ahead and navigate to Navigate to:

Applications and Services Logs → Microsoft → Intune → ODJConnectorService

Then go ahead and review the available Admin and Operational logs for:
- Offline Domain Join requests
- Computer account creation
- ODJ blob generation
- Connector communication errors
- Active Directory permission errors

- The connector's Managed Service Account (MSA) uses its delegated permissions to create the computer object within the designated OU.

Once the ODJ blob is returned to Intune, the Lenovo desktop downloads and applies it locally before restarting.</p>
 </p>

<h4> Monitoring Device Enrollment</h4>

<p> During provisioning, I monitored the device's enrollment progress and its registration within the Microsoft Intune and Microsoft Entra admin centers.</p>

<p> When displayed, the Enrollment Status Page (ESP) provides visibility into three stages of provisioning.</p>

<img width="698" height="145" alt="Screenshot 2026-12-26 145553" src="https://github.com/user-attachments/assets/2cb6af5b-224a-4061-8634-f967bea1ded1" />

<h4> Microsoft Intune Admin Center</h4>

<p>Navigate to Devices → All devices.

Verify the following information:
- Device name
- Serial number
- Enrollment date
- Managed by Microsoft Intune
- Primary user
- Last check-in
- Compliance status</p>

<img width="1657" height="737" alt="cool" src="https://github.com/user-attachments/assets/cc987504-c301-44ba-b8f6-63e3ea94e04b" />

<h4> Microsoft Entra admin center</h4>

<p>Navigate to Identity → Devices → All devices.

Verify the device's join type and registration status.
Local device validation
After completing provisioning and signing in, run the following command to verify the device's join state.</p>

<img width="1126" height="820" alt="image" src="https://github.com/user-attachments/assets/22d21d0f-002e-4b78-8453-a53aeda4a4b9" />


<p> dsregcmd /status 

+------------------------------------------------+
| Device State                                   |
+------------------------------------------------+

AzureAdJoined : YES
EnterpriseJoined : NO
DomainJoined : YES
DomainName : <AD-DOMAIN>
</p>
