# Configuring Switches in Packet Tracer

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