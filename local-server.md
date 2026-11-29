# Local server without MariaDB

Confirmed on the Berner Cup PCs on 3 Oct 2026. SET was v12.2.0 build 2.

## Database mode

The working database was not MariaDB. SET was set to Use local / network database, Kickboxing, MYSQL - External DB Server.

The port was 27000.

On SET 12.2.0 build 3 (local test, 6 Oct 2026): Database Type offers only H2 - Integrated DB Server and MYSQL - External DB Server. The local copy uses H2 - Integrated DB Server. That is the local copy's setting. The 7. Berner Cup 2026 venue setting stays MYSQL - External DB Server on port 27000.

At 2. Letzi Cup on 29 Nov 2026 the other client PCs used H2 - Integrated DB Server. Copy Database Type from a PC that is already connected. Do not switch a live event to the other type. See [H2 on a client PC](local-server.md?id=h2-on-a-client-pc).

![Use local / network database and Database Type](img/local-server/00-local-network-database-type.png)

![Database Type values](img/local-server/00b-database-type-options.png)

This is the setting the 7. Berner Cup 2026 server PC uses: Database Type MYSQL - External DB Server and Port 27000. On SET 12.2.0 build 3 (local test, 6 Oct 2026): with MYSQL selected, Port and DB-Username become editable, "Create DB User for remote access" becomes active, and "Local H2 Databases..." greys out. In the test 27000 was typed into Port and Connect was not pressed. Database Type was then set back to H2 - Integrated DB Server and Port back to 3306. The DB-Password field is blurred in the screenshot.

![MYSQL - External DB Server, Port 27000](img/local-server/03-mysql-port-27000.png)

On a laptop or any PC other than the server, press Connect only once the server PC is reachable. Run Test connection first. See "Scale PC test" below. For the client PC at 2. Letzi Cup, see [Client PC on the SET LAN](local-server.md?id=client-pc-on-the-set-lan) and [H2 on a client PC](local-server.md?id=h2-on-a-client-pc).

The database name that opened 7. Berner Cup 2026 was 2026bernercup. A database field of mydb opened 1. Alpen Open 2026 instead. Confirm the event list says 7. Berner Cup 2026 before continuing.

On SET 12.2.0 build 3 (local test, 6 Oct 2026): the window title does not show the event name. Check the top node of Panels, then Main Tree Menu. On the local copy it read 7. Berner Cup 2026 (local). The EVENT column of the Events panel shows the same name, cut off as 7. Berner C...

![Main Tree Menu top node with the event name](img/local-server/01-main-tree-root.png)

![Events panel, EVENT column](img/local-server/02-events-panel.png)

## Server PC

On the server PC (Haupttisch), Server was localhost. The DB user was root. The SET login that worked on the scale PC was the username from the database backup. That login was not the Windows user and was not the admin login.

The venue server PC was not available for a screenshot. On SET 12.2.0 build 3 (local test, 6 Oct 2026) the same two fields showed Server localhost and DB-Username root.

![Server localhost, DB-Username root](img/local-server/04-server-db-username.png)

ipconfig on the Haupttisch showed IPv4 192.168.x.125, mask 255.255.255.0, and Wi-Fi disconnected. That address was then changed to 192.168.x.10 so the scale PC could reach it.

The scale PC address seen earlier was 192.168.x.227. The router was 192.168.x.254.

The server address 192.168.x.10 above is 192.168.35.10. The router 192.168.x.254 is 192.168.35.254. Confirmed at 2. Letzi Cup on 29 Nov 2026. See [Client PC on the SET LAN](local-server.md?id=client-pc-on-the-set-lan).

## Scale PC test

The Test connection that succeeded used Server 192.168.x.10, port 27000, database 2026bernercup, and user root. Do not click Connect until Test connection succeeds.

The venue Test connection was not captured. The screenshot is the local test on SET 12.2.0 build 3 (6 Oct 2026), against the H2 copy and not a server PC. The "Attention!" box said "Connecting the database was successful".

![Attention!, Connecting the database was successful, local H2 test](img/go-offline/01e2-test-connection-ok.png)

## Address already in use

An earlier PC was already at 192.168.x.10. That PC did not work. Private and Public firewalls were enabled, and nothing was listening on port 27000. Do not use that PC as the setup. The working server was the Haupttisch after its address was set to 192.168.x.10.

## SQL import

The SQL file used was 2026bernercup.sql. It was imported with Import Database-Backup from SQL file. A finished import log said Server localhost, Port 27000, DB-Username root, and created database 2026bernercup.

The venue import was not captured. On SET 12.2.0 build 3 (local test, 6 Oct 2026) the import was repeated on a local H2 copy. Import Database-Backup from SQL file is the fourth option in the connection window.

![Import Database-Backup from SQL file](img/open-sql-backup/03-import-radio.png)

When the import is done, SET shows "Process finished!". Click OK.

![Process finished!, OK](img/open-sql-backup/09-process-finished.png)

The import log behind it read Server localhost and Port 9092, because the local copy uses H2. At the Berner Cup the port was 27000. The log ends with "Finished import!". The file path is blurred.

![Import log, Server localhost, Port 9092, Finished import!](img/local-server/05-import-log-finished.png)

The full steps are on [Open a SET database backup](open-sql-backup.md).

## Client PC on the SET LAN

Confirmed at 2. Letzi Cup on 29 Nov 2026.

A client PC on DHCP showed IPv4 172.16.1.102 under Windows Settings. The network name was "Nicht identifiziertes Netzwerk". Ping to the SET server 192.168.35.10 failed with "Allgemeiner Fehler" and 100% loss. 172.16.1.102 is on a different network than the SET LAN.

The static IPv4 that worked was entered via "IP-Einstellungen Bearbeiten". The dropdown was "Manuell". "IPv4" was "Ein".

- "IP-Adresse": 192.168.35.100
- "Subnetzpräfixlänge": 24
- "Gateway": 192.168.35.254
- "Bevorzugter DNS" and "Alternativer DNS" were left empty

Then "Speichern". ping 192.168.35.10 succeeded (1 to 2 ms, 0% loss).

On Windows 10/11 the field is labelled "Subnetzpräfixlänge", not "Subnetzmaske". Enter 24. Do not enter 255.255.255.0 in that field. The equivalent mask is 255.255.255.0.

This is the same LAN as at 7. Berner Cup 2026. The server is 192.168.35.10. The router/gateway is 192.168.35.254.

"Nicht identifiziertes Netzwerk" can stay. It is normal on this LAN without internet. It does not block SET once ping works.

## H2 on a client PC

Confirmed at 2. Letzi Cup on 29 Nov 2026.

At 2. Letzi Cup the other client PCs used Database Type "H2 - Integrated DB Server". At 7. Berner Cup 2026 the setting was "MYSQL - External DB Server", server 192.168.35.10, port 27000. Keep both. Copy Database Type from a PC that is already connected. Do not switch a live event to the other type.

The connection radio is "Use local / network database". Do not use "Import Database-Backup from SQL file" or "Remote Import" just to join the other PCs.

This check from the client 192.168.35.100 succeeded in PowerShell. H2 listens on 9092.

```
Test-NetConnection 192.168.35.10 -Port 9092
```

TcpTestSucceeded : True.

Broken Connection Settings produced:

"Error connecting the database! ... org.h2.jdbc.JdbcSQLException ... UnknownHostException: Der angegebene Host ist unbekannt (letzicup2); letzicup2:9092"

The fields were:

- Database Type: "H2 - Integrated DB Server"
- Database: 192.168.35.10
- Server: letzicup2
- Port: 3306, greyed out. SET does not allow changing it on H2.

The IP was in the Database box and the database name was in the Server box. SET looks up the Server value as a hostname. Port 3306 is MySQL. H2 still used 9092, so the error shows letzicup2:9092.

The fields that worked:

- Database Type: "H2 - Integrated DB Server". Leave it.
- Database: letzicup2
- Server: 192.168.35.10
- Port: leave the grey field alone. H2 uses 9092.

Then "Test connection". The connection succeeded.

letzicup2 is the H2 database name used at this event. It is not a value to copy blindly next time. Next event, copy the Database name from a working PC. Server is the IPv4 of the PC that runs the H2 server. At this event that address was 192.168.35.10.
