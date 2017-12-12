# Details: linuxmuster-client-tor-browser-bundle 

*  Lädt bei der Installation das Tor Browser Bundle (TBB) von https://www.torproject.org/projects/torbrowser.html.

*  Im Unity Dash findet sich das Start-Script als "Tor Browser Bundle".
    * Jeder User kann mit diesem Start-Script dieses *.tar.xz nach /tmp entpacken und benutzen. 
    * Vorherige Entpackungen/Installationen werden entfernt.
    * Man startet also ein frisch entpacktes TBB, ohne Cookies, ...
    * Im Terminal kann es mit ''linuxmuster-client-tor-browser-bundle'' gestartet werden.

*  Wenn upsteam eine neue Version herauskommt, wird dort das *.tar.xz entfernt. In einem solchen Fall bleibt das Paket "linuxmuster-client-tor-browser-bundle" unkonfiguriert, weil das Download Script mit Fehler endet. Bitte Bescheid geben. ein neues Paket behebt dann den Fehler. 

*  mit ''linuxmuster-client-tor-browser-bundle-downloader'' kann als root der Download manuell angestossen werden.
    
* Näheres siehe  ''linuxmuster-client-tor-browser-bundle-downloader help''

*  Pflege:
    
* Alte Downloads sollten von Zeit zu Zeit entfernt werden mit:
`linuxmuster-client-tor-browser-bundle-downloader cleanup`

## Changelog

    0.2.2-1 : 
    - Use TBB 3.5.2, Detect 32bit/64 bit before download
    0.2.0-2 : 
    - Use TBB 3.5, Detect 32bit/64 bit before download


## Auf welcher Distribution kann man installieren?

Das Paket enthält keine Abhängigkeiten zu anderen Paketen.
Deshalb kann es auf jedem Ubuntu 12.04 precise pangolin verwendet werden.
Wahrscheinlich auch auf allen Debian-basierten Distributionen.

Also auf allen euren Laptops, Desktops, ...

## To do

Signaturen benutzen um den download zu verifizieren