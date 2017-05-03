Quacker is a monitoring tool that watches systems and quacks (notifies) when conditions are met.  It is configured using XML, which may be specified in many files to encapsulate different logical groups of servers.
   
    <configuration>
      <servers>
        <services>
          <serviceChecks>
            <!-- Service checks go here -->
          </serviceChecks>
        </services>
      </servers>
      <notifiers>
        <!-- Notifiers go here -->
      </notifiers>
    </configuration>

# Service Checks

Quacker is fluent in a wide variety of protocols, and may be easily extended to add new protocols.  The protocol of a `serviceCheck` is specified by the `type` element.

## [ICMP Ping](https://en.wikipedia.org/wiki/Ping_(networking_utility)) 
Quacker can ping a server to measure latency (currently over IPV4, not IPV6). 

## [Munin](http://munin-monitoring.org/)
Quacker can interrogate a server running `munin-node` for any metric made available by a munin plugin (eg CPU, memory, network usage etc).

## [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) 
Quacker can make HTTP connections, either unsecured or using credentials, to any open port on a server.

## [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol)
Quacker can connect to a directory server.

## [XMPP](https://en.wikipedia.org/wiki/XMPP) ([Jabber](https://www.jabber.org/))
Quacker can 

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
- log file

Quacker is configured with XML.