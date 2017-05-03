Quacker is a monitoring tool that watches systems and quacks (notifies) when conditions are met.

# Service Checks

## [ICMP Ping](https://en.wikipedia.org/wiki/Ping_(networking_utility)) 
asks a server to (currently IPV4, not IPV6) 

## [Munin](http://munin-monitoring.org/)
Quacker can interrogate a server running munin-node for details about .

- Protocols:
  - [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) (unsecured / with credentials)
  - [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol)
  - [XMPP](https://en.wikipedia.org/wiki/XMPP) ([Jabber](https://www.jabber.org/))
  - [SVN](https://subversion.apache.org/)
  - [SMB](https://en.wikipedia.org/wiki/Server_Message_Block) / [Samba](https://www.samba.org/samba/)
- Databases:
  - [Oracle DB](https://www.oracle.com/database)
  - [MySQL](https://www.mysql.com/)
  - [MongoDB](https://www.mongodb.com)
- Caches:
  - [MemCached](https://memcached.org/)

Quacker quacks via:
- email

Quacker logs into:
- MongoDB

Quacker is configured with XML.