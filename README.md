<h1>Windows Autopilot Deployment with Microsoft Entra Hybrid Join and Intune<h1></h1>

<h2>Project Overview</h2>

<p></p>In this lab, we configure a hybrid identity environment by integrating on-premises Active Directory Domain Services (AD DS) with Microsoft Entra ID using Microsoft Entra Connect Sync.We then configure Windows Autopilot and Microsoft Intune to automate device provisioning, enrollment, and domain joining through the Windows Out-of-Box Experience (OOBE). This includes configuring the Intune Connector for Active Directory, delegating organizational unit (OU) permissions, and deploying Autopilot and Domain Join configuration profiles.<p>

<h2>Lab Objectives</h2>

<ul>
  <li>Configure a hybrid identity environment.</li>
  <li>Synchronize on-premises identities with Microsoft Entra ID.</li>
  <li>Configure the Intune Connector for Active Directory.</li>
  <li>Configure managed service account permissions and OU delegation.</li>
  <li>Register devices with Windows Autopilot.</li>
  <li>Configure automatic MDM enrollment.</li>
  <li>Deploy a user-driven Microsoft Entra hybrid join profile.</li>
  <li>Troubleshoot and validate device enrollment.</li>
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

<h2>Phase 1 - Configuring the Virtual Network Environment</h2>

<p>
In this lab we are g
</p>
