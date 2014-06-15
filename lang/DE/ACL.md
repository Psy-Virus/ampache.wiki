# Zugriffskontrollliste

Ampache unterstützt IP/DNS basierende Zugriffskontrolllisten (ACL) für verschiedene Aktionen und Interaktionen mit Ampache. Standardmäßig sind sie deaktiviert. Um sie verwenden zu können, musst du in der _/config/ampache.cfg.php_ die Option access_control auf true setzen.

Auszug aus der _/config/ampache.cfg.php_ :
```
  ; Use Access List
  ; Toggle this on if you want ampache to pay attention to the access list
  ; and only allow streaming/downloading/xml-rpc from known hosts xml-rpc 
  ; will not work without this on.
  ; NOTE: Default Behavior is DENY FROM ALL
  ; DEFAULT: false
  ;access_control = "false"
```

In der Standardkonfiguration sind die ACL auf "alles verbieten" eingerichtet. Es gibt verschiedene Stufen und Typen.

## Start IP & End IP

Dies ist der IP Bereich. Die IP Gruppen müssen sich nciht im selben Subnetz befinden. Momentan wird nur IPv4 unterstützt.

Beispiel:

**Alle IP Adressen zulassen**

`0.0.0.0 - 255.255.255.255`

**Nur 10.x - IP Adressen zulassen**

`10.0.0.0 - 10.255.255.255`


## ACL Typen

  * **Benutzeroberfläche** - Zugriff auf die Benutzeroberfläche
    * Beschränkt Login basierend auf der IP Adresse
    * Standard: Alle IP Adressen gesperrt
  * **Streamen** - Kontrolliert den Zugriff auf die Stream- und/oder Downloadfunktion
    * Kontrolliert den Zugriff auf /play/index.php basierend auf IP + USER
    * Standard: Alle IP Adressen gesperrt
  * **Lokales Netzwerk** - ACL für das lokale Netzwerk (LAN)
    * Ist von der Option "downsample remote" in der Konfigurationsdatei abhängig
    * Legt fest, welche IP Adressen für den Server als Lokal (LAN) und welche für das Internet (WAN) gelten
    * Standard: Nicht zutreffend
  * **RPC (Remote Prozeduraufruf)** - Steuert den entfernten Zugriff auf deine Ampache-Installation
    * Entfernter Zugrif auf die [XML API](XML-API) 
    * Entfernte Synchronisierung über XML-RPC. 
    * Regeln basieren auf IP + Benutzer + Schlüssel; Schlüssel sollte nicht leer sein
    * Standard: Alles gesperrt

## Benutzer-ACL

Ampache erlaubt dir die Zuweisung von ACL pro Benutzer. Dies ist zum Beispiel nützlich, wenn du nur bestimmten Benutzern die erlaubnis zur Verbindung mit der API oder zum Beispiel die Verwendung der Stream-Funktion erlauben willst. Der Standard ist 'System', was gleichbedeutend für alle Benutzer deiner Ampache-Installation steht. 

## Zugriffsstufen

Diese Option ist nicht vollständig implementiert. Mehr dazu später.

## ACL erstellen

ACl können nur von Administratoren mit vollen Rechten erstellt werden. Du kannst sie im Admin-Menü unter [Zugriffskontrolle] -> [ACL Hinzufügen] finden.