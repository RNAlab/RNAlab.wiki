# Part A: Review Wiki

While connected to the network at the lab, take some time to review the wiki for best practices when using the clusters: http://itwiki.ccbr.utoronto.ca/index.php/Clusters

You will need to make note of the hostname of the master node for the DC cluster.

Other things to note:

- Lab has shared memory with total capacity of 11TB
  - home (will backup): `/home/rnalab/{username}`
  - lab scratch folder (no backup) : `/home/rnalab/scratch`
  - lab shared folder (will backup) : `/home/rnalab/shared`
  - We set up a RNALab-specific storage node with write access: vavilov.ccbr.utoronto.ca 
  - All compute nodes used same disk storage, writing data on any nodes will be accessible by any other
- Output from jobs is written to `pbs-output`
- For other IT help, contact: jeffs.liu@utoronto.ca

# Part B: Set-up while using office network

The first thing you need to do is SSH into the master node of the clusters for the first time.
Open up terminal or a command prompt and type in this command:

```bash
ssh {username}@{DC node}
```

Your initial password is included in the emailed instructions, use that to log-in.

Next, you will need to change your password. Use this command:

```bash
yppasswd
```

First enter the old password, then enter your new password.

Take note of the `.zip` file containing your VPN access files in your user directory for a later step.

Repeat these steps for the RC cluster. Exit from the remote connection (or open a new terminal):

```bash
exit
```

Then ssh into the RC/Boltzman cluster:

```bash
ssh {username}@{RC node}
```

or

```bash
ssh {username}@{Boltzmann node}
```

Then change your password as described above.

## Transfer VPN File from the cluster to your local machine

From your local machine run the following:

```bash
scp {username}@{DC node}:/home/rnalab/{username}/{name of zip file on cluster}.zip /{Local directory}
```

Note, you can copy the vpn files from any of the clusters.

## SSH into Cluster from VS Code

Install VS Code and `Remote-ssh` [extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) if needed.

Open the Remote-ssh config file:

- For Mac: `Cmd + Shift + P` >Remote-SSH:Open SSH Configuration File
- For Windows: `Ctrl + Shift + P` >Remote-SSH:Open SSH Configuration File

In your config file paste this config

```yml
Host {DC node}
HostName {DC node}
User {your username}
```

After saving, connect to the host using Remote-SSH (`>Remote-SSH:Connect to Host`) and it should give you an option to then enter your password. Enter your password and then wait for it setup.

Initial setup of the VS Code connection client may take a while (~5 min or more). If it times out, try again or increase the connection limit in your VSCode configuration. After the initial setup you'll be able to connect much faster.

## Job manangement

Review the wiki for submitting jobs and policies around job management: http://itwiki.ccbr.utoronto.ca/index.php/Clusters#Cluster_scripts_and_job_policy

In particular, note that it's not advised to use the master node for running scripts or jobs.

# Part C: VPN account and client installation

You need the VPN file with certificates/keys/configs. So either its been sent to your secondary email address or you followed the steps above to downloaded it from the cluster.

## VPN Client Installation

1). Download and install the latest stable Tunnelblick with the link given to you. After that, here are the steps for setup:

2). VPN Client Installation

2.1). Mac OSX, note that ignore the "public IP not changed" warning
after VPN tunnel is connected.

2.1.1). Download and install the latest stable Tunnelblick at
https://can01.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftunnelblick.net%2F&data=05%7C01%7Cpurav.gupta%40mail.utoronto.ca%7Cb1c937f723764e73a7dc08dbae5470a9%7C78aac2262f034b4d9037b46d56c55210%7C0%7C0%7C638295449913262035%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=uMUwLcWE9ZyKexZxDWxxTVPmQUMhet01XG5hAb4%2BFPo%3D&reserved=0, If an older version is installed, please
remove it first before install. During installation, choose whether you have configure or you will create config manually, leave other options as default. You will need to provide a "root" password to get it installed.

2.1.2). Create two folders on your desktop, one called
"ccbr-nodefroute", the other called "ccbr-defroute".

2.1.3). Open/Unzip "yourfullname.zip", copy "ca.crt","yourfullname.crt",
"yourfullname.key", "ccbr-unix-nodefroute.conf" to folder "ccbr-nodefroute".

2.1.4). Copy "ca.crt", "yourfullname.crt",
"yourfullname.key","ccbr-unix-defroute.conf" to folder "ccbr-defroute".

2.1.5). Rename folder "ccbr-nodefroute" to "ccbr-nodefroute.tblk".

2.1.6). Rename the folder "ccbr-defroute" to "ccbr-defroute.tblk".

2.1.7). Double click the folder "ccbr-nodefroute.tblk" and choose
install (for every user).

2.1.8). Double click the folder "ccbr-defroute.tblk" and choose install
(for every user).

2.1.9) Start tunnelblick, click its icon on top right hand corner, you
should see two connections, ccbr-nodefroute and ccbr-defroute.

Connect ccbr-nodefroute, if things were set up properly, you should be
able to connect after typing in the VPN password.

2.2). Windows XP/Vista/7/8/10/11 - download latest stable version
OpenVPN client at https://can01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fopenvpn.net%2Fcommunity-downloads%2F&data=05%7C01%7Cpurav.gupta%40mail.utoronto.ca%7Cb1c937f723764e73a7dc08dbae5470a9%7C78aac2262f034b4d9037b46d56c55210%7C0%7C0%7C638295449913262035%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=1WdgDCP%2ByHWN8BXv4UQ6LMrDnJ6iFM08pvIyKunONL4%3D&reserved=0, run the
installation program, after it is installed, unzip "yourfullname.zip" to
sub-directory "C:\Users\your-user-name\Documents\OpenVPN". Start OpenVPN GUI (if may already automatically started), you will see an icon on the right hand bottom task bar, right click it and connect to"ccbr-windows-nodefault", then type in your VPN password.

2.3). Linux users - check https://can01.safelinks.protection.outlook.com/?url=http%3A%2F%2Fopenvpn.net%2Fhowto.html%23install&data=05%7C01%7Cpurav.gupta%40mail.utoronto.ca%7Cb1c937f723764e73a7dc08dbae5470a9%7C78aac2262f034b4d9037b46d56c55210%7C0%7C0%7C638295449913262035%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=4qZHvWROJe6x1HD6Ar8DlED1dwdkR%2Bi1VqEaavN3oLY%3D&reserved=0 Linux
usually comes with OpenVPN but if this is not installed by default, it
can be installed via package manager. Run "sudo openvpn --config
ccbr-unix-nodefroute.conf" to connect.

After setting up everything you can now quickly access the donnelly cluster by connecting to this VPN and then ssh'ing via VS Code or any other preferred IDE