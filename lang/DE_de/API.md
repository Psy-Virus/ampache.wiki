# Ampache API

Ampache verwendet eine offene API, die es zum Beispiel Anwendungen von Drittanbietern ermöglicht, mit der von Ampache verwalteten Musik, den Metadaten und den Album-Covern zu interagieren. Primär ist die API dafür gedacht, Ampache auf Mobile Geräte wie Handys und Tablets zu bringen, die einen nativen Client verwenden um eine Benutzung des Webbrowsers zu vermeiden. Eine Vollständige Dokumentation für die Ampache-API findest du unter: [XML-API Development](XML-API).

## Die verwendung der API aktivieren
In der Standardkonfiguration ist die API deaktiviert. Bei Versionen älter als 3.5.4. Sind einige Modifikationen der Ampache Konfiguration von nöten um sie zu aktivieren. 

### API/RPC ACL Eintrag erstellen
Ab Ampache 3.5.4 sollte die API ohne Modifikation der Konfiguration funktionieren. Wenn du Ampache von einer älteren Version aktualisierst, musst du einen API/RPC [Access Control List](ACL)-Eintrag für die IP-Adressbereiche, die auf die API Zugriff haben sollen, einrichten.

Im Normalfall möchte ja Jeder, dass die API von allen erreichbar ist. Um das zu ermöglichen, gibst du einfach als Start IP _0.0.0.0_ und als End IP _255.255.255.255_ ein. Wenn du den ACL Eintrag erstellst, lass am Besten alles auf der Standardeinstellung, außer du weißt, was du tust.  Du solltest allerdings auch darauf achten, dass die Option 'access_control' auf true steht (access_control=true).
Wenn du Ampache von einer älteren Version als 3.4.x aktualisiert hast, ist 'access_control' standardmäßig deaktiviert. 

Troubleshooting:
 * Die API ab Version 3.5.x Verwendet den Benutzernamen und das Passwort, welches auch für den Login über das Webinterface verwendet wird. Wenn du deine Ampache Installation gerade von Version 3.4.x aktualisiert hast, musst du dich einmal einloggen und dein Passwort zurück setzen um die API über dein Benutzerkonto verwenden zu können.

 * Wird dir ein ACL Fehler ausgegeben, liegt das wahrscheinlich daran, dass du entweder vergessen hast einen [ACL Eintrag](ACL) für die API zu setzen oder, dass die IP von der aus zugegriffen werden soll, außerhalb des eingestellten IP Adressbereiches liegt. Vielleicht solltest du auch das [erstellen einer Log-Datei](Troubleshooting#Enable-Logging) aktivieren, um zusätzliche Informationen zu erhaltenACL.

 * Im Bezug auf Amarok kann es auch zu einer falsch positiven Fehlermeldung kommen. Amarok erkennt eventuell eine zu alte RPC Version deiner Ampache Installation, gibt sie jedoch nicht aus und versucht dann sich über die ACL hinweg zusetzen und du bekommst die Fehlermeldung nicht, weil die ACL fehlerhaft ist; sondern weil die Version einfach zu alt ist. Amarok zeigt nur die letzten Fehler und nicht die Ursachen an.

# SubSonic API
Auf deinen Ampache Server kann auch über die Subsonic API zugegriffen werden. Es sind jedoch einige Voreinstellungen nötig:
 * Du musst _SubSonic Backend_ in den Systemeinstellungen aktivieren.
 * Default configuration is for Apache web server, you have to adapt /rest/.htaccess script for your web server if you're not using Apache
 * Url rewriting Apache mod must be enabled and your Apache configuration must allow configuration override (AllowOverride all).
If you use Nginx, htaccess is not read. You must add this lines in you VHost file:

```nginx
if ( !-d $request_filename ) {
	rewrite ^/rest/(.*)\.view$ /rest/index.php?action=$1 last;
}

location /rest/ {
	limit_except GET POST {
		deny all;
	}
}
```

 * Access control and XML-API must be [enabled](API#enabling-use-of-the-api)
 * PHP cUrl mod is highly recommended
 * To not break few clients, Authorization header should be passed (some Apache module can remove this header for security reason). To be sure, please add the following directive in your Apache configuration : ``SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1``

Once these prerequisites matched, the best test is to open http://localhost/ampache/rest/ping.view page with your browser and see the output.
You should get the following XML response:
```xml
<subsonic-response version="1.10.1" status="failed">
    <error code="10" message="Required parameter is missing."/>
</subsonic-response>
```

# Plex API
Your Ampache server can be accessed through Plex API but there is some prerequisite for that:
 * You must enable _Plex Backend_ in System settings.
 * Default configuration is for Apache web server, you have to adapt /plex/.htaccess script for your web server if you're not using Apache
 * Url rewriting Apache mod must be enabled
 * You have to setup a dedicated Virtual Host for Plex backend pointing to /plex subdirectory, and listen on port 32400 (recommended). Vhost example:
```
<VirtualHost *:32400>
    DocumentRoot /var/local/ampache/plex/
    
    Alias /: /var/local/ampache/plex/
    
    <Directory "/var/local/ampache/plex/">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
            Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```
 * Access control and XML-API must be enabled
 * *http_host* setting in ampache.cfg.php must be configured
 * PHP cUrl mod must be installed
 * Plex users are linked to Ampache users based on e-mail address. Setup correctly your user email address or disable this feature in the following management interface.
 * Administrate and publish the server to myPlex with http://localhost:32400/web