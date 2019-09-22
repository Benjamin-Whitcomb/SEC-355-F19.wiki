# Configuring Switches in Packet Tracer
* enable secret _password_
* service password encryption
* SSH
  * lldp run
  * ip domain-lookup
  * ip domain-name _name.com_
  * ip name-server _ip address_
  * username _name_ privilege 15 password 7(0) _password_
  * crypto key generate rsa
  * ssh authentication-retires 3
  * ssh time-out
* Allowing for console access
  * line con 0
  * password ciscoconsole
  * logging synchronous
  * login local
* Telnet
  * line vty 0 15
  * exec-timeout 8 20
  * password _password_
  * logging synchronous
  * login local
  * exec-timeout 0 0
  * transport input ALL
  * do wr
* show mac table
  * show mac address-table
 