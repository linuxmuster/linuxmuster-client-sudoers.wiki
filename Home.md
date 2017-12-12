# Details: linuxmuster-client-sudoers


## Was ist das Problem?

Auf unserem Linuxclient sind dem normalen user bzw. Lehrer MEHR Dinge erlaubt, als auf einem Linux-System sonst möglich. Dazu sind einige sudoers-Einträge notwendig.

''sudoers'' funktioniert so, dass der für einen user letzte zutreffende Eintrag gewinnt. Damit gibt es folgendes Problem:

 1.  Paket A will das script ''/usr/sbin/sudo-a'' für alle user als user root PASSWORTLOS ausführen lassen können.
 2.  Paket B will allen Lehrern erlauben, alle Scripte mit sudo als root MIT PASSWORTANGABE ausführen zu lassen.

Wird zuerst der sudo-Eintrag von B gelesen, ist alles OK.

Wird aber zuerst der Eintrag von A gelesen und dann B passiert folgendes:

 1.  Eintrag A erlaubt einem Lehrer ''/usr/sbin/sudo-a'' passwortlos ausuführen
 2.  Eintrag B erlaubt dem Lehrer dann ALLE Scripte auszuführen. Aber MIT Passwortangabe.

Der Eintrag von A ist also für die Katz und wird überschrieben (Last entry wins)


Deshalb ist es notwendig, sich über die Reihenfolge von ''sudoers'' Gedanken zu machen.

## Abarbeitungs-Reihenfolge der sudoers-Dateien 

Die Abarbeitung geschieht in folgender Reihenfolge:

 1.  Begonnen wird in der Datei ''/etc/sudoers''. Diese wird abgearbeitet, bis zur Zeile ''#includedir /etc/sudoers.d''
 2.  Dann kommen die Dateien im Verzeichnis ''/etc/sudoers.d'' dran. In alphanumerischer Reihenfolge (Zahlen von 0-9, dann Buchstaben von a-z, Grossbuchstaben vermutlich nach allen Kleinbuchstaben). Dies sind Dateien, oft von einem Installations-Paket installiert werden.
 3.  Weiter geht es mit der restlichen Datei ''/etc/sudoers''. Dies ist der Bereich für den ''root'' eines Rechners, der -- auch entgegen den Paketdateien -- das letzte Wort hat.

## Umsetzung im Linuxclient

Für den Linuxclient ergeben sich daher folgende Regeln zur Umsetzung:


*  Pakete/Linbo-Cloop-Image keine Einträge in ''/etc/sudoers''. Dies ist dem ''root'' eines Systems vorbehalten.

*  Einträge die generell alles freigeben (Alle Lehrer durfen alle scripte mit sudo ausführen) müssen sehr früh verarbeitet werden.

*  Einträge die nur EIN script freigeben, dies aber sehr speziell (z.B. PASSWORTLOS), müssen spät abgearbeitet werden, um ihre Wirkung zu erhalten

*  Um die unsichere Reihenfolge durch den Paketnamen zu umgehen, werden Zahlen vorangestellt, die die Reihenfolge angeben.

### Konkretes Beispiel:

#### /etc/sudoers

Die Datei enthält KEINE Modifikationen der linuxmuster-Pakete

#### Verzeichnis /etc/sudoers.d

Paket ''Linuxmuster-client-sudoers'' erlaubt allen Lehrern alle Scripte mit Passwortangabe auszuführen. Ebenso der Gruppe ''p_sudo'' den usern ''administrator'' und ''pgmadmin'':

    # linuxmuster: administrator may gain root privileges
    administrator ALL=(ALL) ALL
    
    # linuxmuster: pgmadmin may gain root privileges
    pgmadmin ALL=(ALL) ALL
    
    %teachers ALL=(ALL) ALL
    %p_sudo ALL=(ALL) ALL

Diese Zeilen werden in die Datei ''/etc/sudoers.d/10-linuxmuster-client-sudoers'' umgezogen.

Paket "leoclient2" erlaubt den Benutzern der Virtualbox (das sind auch Lehrer) das ausführen EINES Scripts OHNE Passwortangabe:

    %vboxusers ALL=NOPASSWD: /usr/bin/leoclient2 --set-permissions

Dieser Eintrag erfolget in ''/etc/sudoers.d/80-leoclient2''. Somit also anhand der Nummer NACH ''/etc/sudoers.d/10-linuxmuster-client-sudoers''


## Paket

Es gibt mittlerweile in Paket ''linuxmuster-client-sudoers'', das die obigen Einstellung mitbringt in ''/usr/share/linuxmuster-client-sudoers'' und sie im postinstall-Script nach ''/etc/sudoers.d/10-linuxmuster-client-sudoers'' kopiert/Überschreibt.

Nach der Installation müssen die obigen Einträge mit ''visudo'' per editor aus ''/etc/sudoers'' entfernt werden. Das ist leider nicht so sinnvoll mit einem Script zu machen. Deshalb sollte das aus dem cloop entfernt werden. Bitte hier Datum einfügen ab wann das nicht mehr im cloop ist. Als Ersatz wird dann das ''linuxmuster-client-sudoers''-Paket installiert.

Das Paket soll erweitert werden, Man soll verschiedene Levels auswählen können. Siehe dazu die Datei ''todo' im git Repository auf [github](https://github.com/linuxmuster/linuxmuster-client-sudoers)
