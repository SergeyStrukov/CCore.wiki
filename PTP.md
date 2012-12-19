**PTP** — packet transaction protocol. It supersedes TCP as a main network protocol for client-server applications. **PTP** is a packet-based, parallel and transactional protocol. It is simple and convenient for the development of "remote call" type interactions. Parallel nature of **PTP** makes obsolete such tricks as multi-threaded FTP download. **PTP** is working atop a packet point-to-point or point-to-multipoint exchange service like UDP (or even raw Ethernet). **PTP** has ability to adapt for smaller MTU lengths, that is important to combine with another network protocols, which can reduce MTU (for example, to implement encapsulation or encryption). 

**CCore** provides an implementation of **PTP** client and server and also a set of derived protocols.

