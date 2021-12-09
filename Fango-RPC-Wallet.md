The '''Fango RPC Wallet''' is an HTTP server that provides a JSON 2.0 RPC interface for payment operations and address management. This will allow you to accept incoming payments, create addresses for multiple users via API and much more.

For information on RPC Wallet API, see the [[RPC Wallet API methods]] page which contains detailed description of each method.

==Download Fango RPC Wallet==

To start integration process you will first need to download the latest release version of [https://github.com/FandomGold/fango/releases Fango CLI suite]

Or you can also always build from [https://github.com/FandomGold/fango/ source code]
=== Generate a new wallet ===

To start using the RPC wallet you first need to generate a 'container'. This container file acts as the only file that stores all the required data to run your service. It will contain user addresses and private keys required to operate them. So make sure to backup this file regularly.

To generate a new container, run the following command:

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --generate-container 

where: 
* '''`<mycontainer>`''' is the container file's name and a path to it (relative or absolute); path is optional in this argument, specifying only a container's name will result in a new file created in the same folder as RPC Wallet
* '''`<mypass>`''' is a secret password for the new wallet file. Whichever you like;
* '''`--generate-container`''' tells RPC wallet to generate a container file and exit.

Note: if '''`<mycontainer>`''' exists Fandom GOLD RPC Wallet will show a notification asking you to provide a different name.

If the operation was successful you will get a corresponding message with your new XFG address. At the same time Fango RPC Wallet will save your container on the local disk (in the same folder where Fango RPC Wallet is located) and shut down.

==Start Fango RPC Wallet== 

There are two ways to start Fango RPC Wallet: 

===Start with a remote connection to daemon===

Remote connection allows you to bind your Fango RPC Wallet to a remote Fango daemon (fangod). Such type of a connection allows Fango RPC Wallet to run on a relatively slow machine while heavy loaded daemon is going to work on a separate powerful server. 

* For local daemons use localhost or 127.0.0.1 as an IP address.
* For remote daemons specify the remote daemon's IP address.

Default Fango daemon ports are 10808 and 18180. 

Use the following command to start Fango RPC Wallet with a remote connection: 

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --daemon-address=<remote_ip> --daemon-port=10818

Note: Fango dæmon (fangod) should be running at the moment RPC wallet is starting in a remote connection mode.

Note: Fango RPC Wallet will still provide some functionality even if Daemon server fails. For example, you will be able to generate addresses for your users.

=== Start as in-process node===

You can also start Fango RPC Wallet with an in-process node. This allows you to start RPC Wallet out-of-box with no external daemon required. You will get a fully functional node for Fango network inside Fango RPC Wallet. You don't have to download or install anything besides Fango RPC Wallet. This approach will help reduce the overheads required for infrastructure maintenance.

Use the following command to start Fango RPC Wallet with an in-process node

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --local

== Configuring Fango RPC Wallet == 

To configure RPC wallet you can use both command line and config file. Config file allows you to configure your settings only once and use "--config" option further. The command below launches Fango RPC Wallet with a specific config file:

 $ ./walletd --config=/home/Downloads/myconfig.conf

To get help on available options run:

 $ ./walletd -h

Please note, Fango RPC Wallet config file may consist only of these options:

{| cellspacing="0" cellpadding="5" border="1"
! Option
! Description
! Config Example
! Console Example
|-
| bind-address
| Which address to bind Fango RPC Wallet to. Default value is 0.0.0.0
| bind-address = 127.0.0.1
| --bind-address=127.0.0.1
|-
| bind-port
| Which port to bind Fango RPC Wallet to. Default value is 18180
| bind-port = 18181
| --bind-port=18181
|-
| dæmon-address
| Fango dæmon (fangod) address for remote dæmon connection infrastructure
| daemon-address = 127.0.0.1
| --daemon-address= 127.0.0.1
|- 
| dæmon-port
| Fango dæmon (fangod) port for remote connection. Default Fango dæmon port is 18180
| daemon-port = 18180
| --daemon-port=18180
|-
| container-file
| '''Mandatory'''. Your container's file name
| container-file = mycontainer
| --container-file=mycontainer
|-
| container-password
| '''Mandatory'''. Your container's password
| container-password = mypassword
| --container-password=mypassword
|- 
| log-file
| A name of log file that you want to use for logging. Default is walletd.log
| log-file = mylog.log
| --log-file=mylog.log
|- 
| server-root
| Working directory that you wish to use for Fango RPC Wallet. Default is current working directory.
| server-root = /home/Downloads/RPCWallet
| --server-root=/home/Downloads/RPCWallet
|-
| log-level
| Level of logging. Default is 1. 
| log-level = 2
| --log-level=2
|-
| testnet
| Allows you to run Fango RPC Wallet in testnet. 
| testnet = no
| --testnet=no
|-
| local
| Option that allows you to start Fango RPC Wallet as an in-process node
| local = true
| --local
|}


Here's an example of a config file:

`  $ cat rpc_wallet.conf `
  `container-file = mycontainer`
  `container-password = mypassword`
  `daemon-port = 18180`
  `bind-port = 18181`
  `testnet = no`

You may specify Fango config directly through console arguments. Here's the same example as above in console: 

 ./walletd --container-file=mycontainer --container-password=mypassword --daemon-port=18180 --bind-port=18181 --testnet=no

Note: config file's path is relative to current working directory, not server root.

Note: options "container-file" and "container-password" should ALWAYS be set (in either command line or config file mode).

Note: "container-file" and "log-file" options are relative to "server-root". "server-root" default is the current working directory.

== Run Fango RPC Wallet ==

Fango RPC wallet can be started in both daemon and console modes. 

*  '''Daemon mode''' - Fango RPC Wallet is launched in the background, while you can continue to work with a console window. 

*  '''Console mode''' - Fango RPC Wallet is launched and prints log messages on the screen.

Fango RPC wallet starts in console mode by default.

===  Start as daemon (UNIX only) === 

To start RPC wallet as daemon just set "--daemon" (or short "-d") option.

 ./walletd --container-file=mycontainer --container-password=mypassword --daemon

Note: it's a common practice for daemons to set server root directory. 

Server root is the directory where RPC Wallet stores all its files. All relative paths in RPC Wallet configuration are relative to the server root directory.

===  Start as service (Windows only) ===

To run RPC wallet as a service on Windows you have to do the following:

1. Create a config file and place it in the same directory as your RPC wallet's executable resides in. 

A note for Windows Users: In case the server root in config file is not specified all paths should be ABSOLUTE. If you set server root you can use relative paths (relative to your server root);

2. Register your Fango Wallet as a service. To do so, run the following command as an ADMINISTRATOR:

` walletd.exe --register-service`

3. After you see message about successful service registration you can run it in your Services panel.

====  Uninstall service (Windows only) ====

If you want to delete RPC wallet you have to unregister windows service first (if you have registered it before). Run as an ADMINISTRATOR:

 walletd.exe --unregister-service


== Fango RPC Wallet JSON RPC API ==

Fango RPC Wallet API allows you to create addresses for your users, accept and send transactions and much more. 

A detailed description for each API method of Fango RPC Wallet can be found at [[RPC Wallet API methods]]
