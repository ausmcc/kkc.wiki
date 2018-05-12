![](https://image.ibb.co/dpozWx/Copy_of_kkc_goldbg_full_215x1480.jpg)

# Linux VPS MN & Windows Wallet setup
This guide will help you setup your **KKC Masternode** using the provided install script.

## Table of contents
- **[What does the script do?](#what-does-the-script-do-?)**
- **[Requirements](#requirements)**
- **[Installation](#linux-vps-setup)**
  - **[Setting up the collateral address](#setting-up-the-collateral-address)**
  	 **[Setting up the VPS](#setting-up-the-vps)** 	
  - **[Configure and start Masternode](#configure-and-start-masternode)**
-# [Installing additional Masternodes](#Installing-additional-Masternodes)

## What does the script do ?
The script installs and configures everything related to the msternode on your **Linux VPS** saving you time. The following steps are done by the script:

- **Resolves VPS Ip Address** - it will try to get the ip address automatically and if it can't for any reason it will ask the user to input it manually
- **Ask for number of masternodes** - it will ask how many masternodes you want to install. If you already installed 2 masternodes for example, the next time you run it and choose 3 masternode, it will add another 3 masternodes alongside your existing 2 masternodes.
- **Update and Upgrade** - script will run ``apt-get update`` and ``apt-get upgrade`` so your VPS is up to date.
- **Setup SWAP (Optional)** - if you have a VPS with only 1GB or ram, you will need to add some swap space so the script can compile the wallet.
- **Install Fail2Ban** - ban hosts that cause multiple authentication errors 
- **Install Firewall** - firewall will be enabled and all the ports needed will be opened.
- **Install Dependecies** - install the required dependencies
- **Install Wallet** - the script will clone the **KKC** github repo, compile the wallet and add it to ``usr/bin``.
- **Configure Wallet** - configure the wallet by adding everything you need in the config file and giving you the necessary info for you windows part of the setup
- **Reboot friendly** - you can always reboot the **VPS** and everything will start back automatically
  

## Requirements
10,000 **KKC** coins

**VPS Server** with **root** access runing **Ubuntu 16.04 x64** operation with the following **minimum** specs:

- **1GHZ** CPU Core
- **1GB** of ram

**Windows** computer with a **ssh client** installed ( **[www.putty.org](http://www.putty.org)** is recommended )

## Creating the VPS
Choose a Ubuntu 16.04 VPS from a provider like Digital Ocean or Vultr

- **Vultr**             https://goo.gl/MGm3vD
- **Digital Ocean**	https://goo.gl/Zho7Ts

**Vultr Example:**

![](https://image.ibb.co/fo2RBx/Vultr.gif)

### Setting up the collateral address
We are going to start with the **collateral address** setup so we can get all the confirmations needed to start the masternode, till we finish the rest of the setup.

**Step 1 - Create new receiving address** 
Go to the **``Receive``** tab on the left and click on **``New Address``** button. In here give it a name, we will call it ``KKC-MN01`` (_but you can call it what ever you want_) and click the **``Ok``** button.

**Step 2 - Send 10,000 KKC Coins** 
Go to the **``Send``** tab on the left and copy paste the address created earlier in the **``Pay to``** input ( the label will be automatically set to the name you gave it in **Step 1**), type in the **``Amount``** input exactly ``10000.00000000``. 
Now double check all the inputs and click on the **``Send``** button in order to send the **10,000** coins to your masternodes collateral address.

**See Video Guide- Send 10,000 KKC Coins** 

![](https://image.ibb.co/kDKgTc/Send10000_KKC.gif)

### Setting up the VPS
Log intro your **VPS** using **[www.putty.org](http://www.putty.org)** or any other **ssh client** you have as **root** and type the following commands:

````
cd
wget "https://raw.githubusercontent.com/ausmcc/kkc/master/Masternode%20Auto%20Script/kkc-install-script.sh"
source kkc-install-script.sh
````

![](https://image.ibb.co/d2AEYc/Create6_MNExample.gif)

The script allows you to install multiple masternodes on a single VPS, you just have to choose how many do you want to setup.

When the script starts it will ask you how many masternodes do you want to install and it will also ask you if you want to add **SWAP**. Add **SWAP** if you only have 1GB of ram on your **Linux VPS**.

After the script finished it will output the **Masternode Ip** and **Masternode Private Key** that you will need to **save** in order to finish the setup. 

The output will look like this:

````
Masternode 1
IP:             123.123.123.123:<PORT>
Private Key:    Dy6PuTS2zAw9HgmVWWLWuEDVAAG7Y9mvZEuRnmr9uVL4hZrhrar
Daemon:         koalakashd1
Core Folder:    .koalakash1
````
````
Masternode 2
IP:             123.123.123.123:<PORT>
Private Key:    DzY56TS2zAw9HgmVWWLWuEDVAAG7Y9mvZEuRnmr9uVL4hZhhkd
Daemon:         koalakashd2
Core Folder:    .koalakash2
````
````
Masternode XX
IP:             123.123.123.123:<PORT>
Private Key:    DzY56TS2zAw9HgmVWWLWuEDVAAG7Y9mvZEuRnmr9uVL4hZhhkd
Daemon:         koalakashdXX
Core Folder:    .koalakashXX
````
**MAKE SURE YOU NOTE THESE DOWN AND KEEP THEM SAFE**

**This video shows 6MN created and sets up 1MN in the wallet**
![](https://image.ibb.co/mSyF6x/6MNSetup.gif)

### Configure and start Masternode
Let's first check if our transaction has at least 10 confirmations. You can do this by going to the **``Transactions Tab``** and just hover over the left icon of the transaction. If it has 10 confirmations you can continue, if not just wait a little longer for it to have at least 10.

**Step 1 - Get the tx and index**
In the wallets top menu, go to **``Help``** and select **``Debug window``**. Type in there ``masternode outputs`` and you will receive something in the following format:

![](https://image.ibb.co/kYuC1x/image.png)

````
{
  "gdnwPmW6XTWvTFENuZgH5MRHvdzhsrbNJs7Upq3hdKWjqF3rN" : "1"
}
````

This output translates to the following:

````
{
  "tx" : "index"
}
````

Now grab your **tx** and **index** and save it near the **Masternode Ip** and **Masternode Private Key** you got from the **smart install script** on the **VPS**.

**Step 2 - Create and start masternode**
Now that we have everything we need, go to the **``Masternode``** tab on the left and select **``My Masternode Nodes``**. 
Click on the **``Create...``** button and fill the fields:
- **Alias** - Whatever name you want, this is only for you to identify each masternode locally
- **Address** - Your **``Masternode Ip``** that you saved from the **smart install script** on the **VPS**
- **PrivKey** - Your **``Masternode Private Key``** that you saved from the **smart install script** on the **VPS**
- **TxHash** - The **``tx``** value you got earlier from **Debug console** by running **``masternode outputs``** command. Do not include the quotes, just the value. 
- **Output Index** - The **``index``** value you got earlier from **Debug console** by running **``masternode outputs``** command. Do not include the quotes, just the numeric value. 
- **Reward Address** - leave empty
- **Reward %** - leave empty


Now click the **``Ok``** button. If the masternode does not appear in the list after clicking the **``Ok``** button, just click on the **``Update button``** and it will appear.

We now have the masternode in the list, make sure your wallet is unlocked ( not just for staking ), select it and click on the **``Start``** button.


# Installing additional Masternodes
When you generate enough rewards or buy additional KKC you might want to set up a new Masternode! The auto script determines how many existing Masternodes have been set up and prompts you for how many additional ones you would like to set up
![](https://image.ibb.co/cyLU5d/image.png)

### This guide was created by @batfinksuperstar
If it help you please feel free to tip here:
- **KKC**   KCBqwXCCaosLFNPQUgpeuNjJWyh57ExDdC
Thank you


