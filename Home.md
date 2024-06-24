# Use Case Analyse
Die momentan geplanten Main Use Cases
|Nr.|Titel| Kurzbeschreibung| Betroffene Applikationen|
|---|-----------|----------------------------------------------------------------------------------------------------|----------------|
|1. |Tracking der GPS-Route| Der Benutzer kann auf der Android Applikation seine Segelroute tracken (GPS Daten tracking) | Android Applikation |
|2. |Erfassung von Notizen für einen Trip | Der Benutzer kann Notizen zu seinem Trip erfassen | Android Applikation |
|3. |Senden der GPS-Daten und Notizen für Weiterverarbeitung| Die getrackten GPS-Daten und die Notizen zum Trip werden für die Weiterverarbeitung und Speicherung der Daten an das .Net Backend gesendet | Android Applikation, .Net Backend |
|4. |Generieren von Log-Berichten aus Notizen | Aus den Notizen werden mithilfe eines AI-Services Log-Berichte generiert | .Net Backend |
|5. |Abspeichern der getrackten Route, Notizen und dem Log-Bericht | Die getrackte Route, Notizen und Log-Berichte werden in einer Datenbank abgespeichert, um die Trips weiter zu managen | .Net Backend |
|5. |Listenansicht der Trips | In der Webapplikation hat der Benutzer die Möglichkeit alle seine Trips in einer Liste anzusehen| Web Applikation, .Net Backend |
|6. |Detailansicht eines Trips (Notizen und Log-Berichts) | In der Webapplikation hat der Benutzer die Möglichkeit, von der Listenansicht auf eine Detailansicht zu navigieren| Web Applikation, .Net Backend |
|7. |Löschen eines Trips | Ein Trip kann vom Benutzer in der Web Applikation gelöscht werden | Web Applikation, .Net Backend |
|8. |Editieren von Notizen| Der Benutzer hat die Möglichkeit, seine Notizen in der Web Applikation zu editieren| Web Applikation, .Net Backend |
|9. |Manuelles Neugenerieren der AI-generierten Log-Berichte aus den Notizen | Der Benutzer kann in der Web Applikation den Log-Bericht aus den Notizen neu generieren lassen | Web Applikation, .Net Backend|

# Detail Use-Case Beschreibung

## Nr. 5: Listenansicht der Trips 
**Hauptakteur:** Benutzer

**Ziel:** Der Benutzer möchte alle seine Trips in einer übersichtlichen Liste auf der Startseite der Web-Applikation anzeigen lassen.

**Vorbedingungen:** keine

### Hauptszenario (Web-Applikation auf Desktop):
1. Der Benutzer navigiert zur Startseite der Web-Applikation.
2. Die Web-Applikation zeigt eine Liste aller Trips des Benutzers an. Die Liste enthält Paging, um die Navigation zu erleichtern.
3. Jeder Trip in der Liste enthält folgende Informationen:
   - **Titel:** Vorschautext des Titels des Trips
   - **Datum:** Datum des Trips (von - bis)
   - **Modified:** Datum, wann der Trip zuletzt modifiziert wurde
   - **Log Report:** Vorschautext des Log Reports
4. Neben jeder Trip-Information werden dem Benutzer zwei Buttons angezeigt:
   - **Delete:** Durch Klicken auf diesen Button kann der Benutzer einen Trip löschen.
   - **Detail:** Durch Klicken auf diesen Button kann der Benutzer zur Detailansicht des Trips navigieren.

### Alternativszenario (Mobile-Ansicht):

1. Der Benutzer navigiert zur Startseite der Web-Applikation auf seinem mobilen Gerät.
2. Die Web-Applikation zeigt eine Liste aller Trips des Benutzers an. Die Liste enthält Paging, um die Navigation zu erleichtern.
3. Jeder Trip in der Liste enthält folgende Informationen:
   - **Titel:** Vorschautext des Titels des Trips
   - **Datum:** Datum des Trips (von - bis)
4. Neben jeder Trip-Information werden dem Benutzer zwei Buttons angezeigt:
   - **Delete:** Durch Klicken auf diesen Button kann der Benutzer einen Trip löschen.
   - **Detail:** Durch Klicken auf diesen Button kann der Benutzer zur Detailansicht des Trips navigieren.

**Nachbedingungen:** Der Benutzer kann alle seine Trips einsehen, einen Trip löschen oder zur Detailansicht eines bestimmten Trips navigieren.

**Ausnahmen:** Keine

**Anmerkungen:** In der Desktop-Ansicht werden zusätzlich die Informationen “Modified” (Datum, wann der Trip zuletzt modifiziert wurde) und “Log Report” (Vorschautext des Log Reports) angezeigt. In der Mobile-Ansicht werden diese Informationen jedoch nicht angezeigt. Es ist keine Anmeldung erforderlich, um auf diese Funktionen zuzugreifen.


# Main Use Case Diagramm

![image](https://github.com/ReginaTraber/doku_test/assets/67420779/039dd387-b4d4-4186-8a55-b8724936fe8e)


# Mockups
* Tripmanager (Web-App): https://balsamiq.cloud/sthe9gr/pl3d7kp/rF627
* Triptracker (Android-App): https://balsamiq.cloud/sthe9gr/pknx85x
