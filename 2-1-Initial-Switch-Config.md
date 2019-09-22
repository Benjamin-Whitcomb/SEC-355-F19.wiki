# Basic Switch Configuration and Navigation Commands
## Config Modes
*  User EXEC Mode
   * Basic monitoring
   * router>
   * Default mode
* Privileged EXEC Mode
  * Admin Access
  * router>#
  * **enable** (from User EXEC Mode)
* Global Config mode
  * Device Wide Config
  * router(config)#
  * **Conf t** (from Priv EXEC Mode)
* Interface Config Mode
  * Interface Config
  * router(config-if)
  * **interface _interface name_** (from Global Conf)
## Setting IP addresses
* interface Vlan1
  * ip address _ip address_ _netmask_
  * ip default-gateway _default gateway address_
## Misc Commands
* Global Conf
  * hostname _hostname_
  * banner motd #
  * enable secret _password_
  * service password encryption
* Allowing for console access
  * line con 0
  * password ciscoconsole
  * logging synchronous
  * login
  * history size 15
  * exec-timeout 6 45
* Telnet
  * line vty 0 15
  * exec-timeout 8 20
  * password _password_
  * logging synchronous
  * login 
  * history size 15 
## Save Config
* copy run start
