# Stake Holder Analyse 
| Gruppe | Einfluss | Interesse | Kategorie | Anforderungen |
| --- | --- | --- | --- | --- |
| Product Owner | hoher Einfluss | hohes Interesse | manage closely | Programm soll die Anforderungen der Stakeholder erfüllen
| Patienten | niedriger Einfluss | hohes Interesse | keep informed | Alle Informationen sollen in einem Programm aufgelistet sein / Auf die Informationen sollte schnell zugegriffen werden / Dateien können eingescannt werden bzw. digitale Dateien hinzufügen / Mit Hilfe von Schlagwörtern kann gesucht werden (sinnvolle Struktur) / Ausgewählte Dateien sollen mit dem Programm geöffnet werden, das auf dem ausführenden PC für ihre Endung hinterlegt ist |
| Arztpraxen/Krankenhäuser | niedriger Einfluss | niedriges Interesse | monitor | Dokumente sollen ohne Anpassung an den Patienten übergeben werden können/ Patienten sollen alle wichtigen Dokumente bereitstellen können  |
| Entwicklerteam | hoher Einfluss | hohes Interesse | manage closely | Möglichst niedriger Entwicklungsaufwand (Daten sollen in keinem "klassischen" Datenbanksystem gespeichert werden / Eingescannte Dateien sollen als PDF gespeichert werden) |
| Regulierungsbehörden| hoher Einfluss | niedriges Interesse | keep satisfied | Patienteninformationen sollen sicher gespeichert sein |
| Investoren | hoher Einfluss | niedriges Interesse | keep satisfied | Wirtschaftlicher Erfolg des Produkts |



# Use Case Diagramm

![image](https://github.com/Oliver-Par/Software-Engineering/assets/101823821/a9afa066-460a-4758-9f1e-45194270ad09)

# Detailed Primary Use Case
* Primary Usecase "Füge Dokumente hinzu":
<html>
<body>
<!--StartFragment-->

Name | #1 Füge Dokumente hinzu
-- | --
Goal | Das vom User ausgewählte Dokument wird im System hinzugefügt.
Actors | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.
Preconditions | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet. Ein Dokument ist digital auf dem Computer vorhanden. **!!!Keine Registrierung und Anmeldung notwendig!!!** 
Success End Condition | Das Dokument ist mit den angegebenen Keywords im System gespeichert. Eine Benachrichtigung wird vom System ausgegeben, dass das Dokument erfolgreich angelegt wurde.
Failed End Condition | Das System legt kein Dokument an und kein Keyword-Formular. Des Weiteren benachrichtigt das System den User, dass das Anlegen des Dokuments erfolglos war.
Trigger | Der User benutzt den „Dokument anlegen“ Button. **!!!Der User tippt 3 in die Konsole um ein Dokument zu speichern!!!**
Main Success Scenario | 1. Der User klickt auf „Dokument anlegen“. **!!!Der User tippt in der Konsole die 3!!!**<br> 2. Das System fordert vom Nutzer, dass ein Dokument zum Hochladen ausgewählt wird. **!!!Das System erwartet vom User Name und den Dateipfad !!!**<br> 3. Der User wählt das Dokument aus, das angelegt werden soll. **!!!Nicht implementiert!!!**<br> 4. Das System erstellt ein Formular, in dem der User zugehörige Keywords dem Dokument hinzufügen kann.<br> 5. Der User gibt die gewünschten Keywords ein, die von einem „;“ geteilt werden. **!!!Der User gibt nach und nach die jeweils abgefragten Suchparameter ein!!!** <br> 6. Der User klickt auf den „Fertig“-Button, wenn er mit seiner Eingabe zufrieden ist. **!!!Das System beendet automatisch den Prozess, sobald alle Eingaben fertig sind!!!** <br> 7. Das System legt das Dokument mit dem dazugehörigen Formular im System ab. <br> 8. Das System benachrichtigt den User, dass das Anlegen des Dokuments erfolgreich war. <br> **!!!9.Das System wird nach Anlegen des Dokuments beendet!!!**
Extensions | 5.1 Wenn der User keine Keywords haben möchte, kann er das Eingabefeld frei lassen.<br> 5.1.1 Das System speichert den Titel des Dokuments als Keyword. (weitermachen mit Schritt 6.)<br> 7.1 Das System kann das Dokument nicht anlegen, falls das Dokument geöffnet ist. **!!!wurde gestrichen!!!** <br> 7.1.1 Das System informiert den User, dass das Anlegen nicht stattfinden kann, da das Dokument geöffnet ist. **!!!Wurde gestrichen!!**
Sub-Variations | 3. Der User sucht ein Dokument per Drag and Drop aus. **!!!wurde gestrichen!!!**
Related Information | Performance Requirement: Das System soll das Anlegen innerhalb von 2 Minuten abgeschlossen haben. Das System soll dem User immer eine Information schicken, warum das Anlegen nicht erfolgreich war.

<!--EndFragment-->
</body>
</html>


* Primary Usecase "Datei suchen":

| Name               | #2 Suche Dokumente                                                                                                      |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| Goal               | User findet das Dokument, welches er sucht.                                                                                |
| Actors             | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.                                                       |
| Preconditions     | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet. **!!!Keine Registrierung und Anmeldung notwendig!!!**                                         |
| Success End Condition | Dem User wird das Dokument welches er gesucht hat angezeigt.                                                    |
| Failed End Condition | Das System zeigt keine Dokumente an und benachrichtigt den User, dass die Keywords auf kein Dokument zutreffen. |
| Trigger            | Der User benutzt die Suchleiste. **!!!Der Benutzer tippt 1 in die Konsole um das Dokument zu suchen!!!**                                                  |
| Main Success Scenario| 1. Der User klickt auf die Suchleiste. **!!!Der User tippt die 1 in der Konsole!!!** <br> 2. Das System erwartet eine Eingabe.<br> 3. Der User gibt Keywords ein, die zu seinem gesuchten Dokument passen.<br> 4. Das System gibt, wenn vorhanden, passende Dokumente aus, die zu den Keywords passen.<br> 5. Der User wählt das gesuchte Dokument aus. **!!!wurde gestrichen, nicht notwendig!!!** |
| Extensions         | 3.1 Der User kann ein oder mehrere Keywords eingeben. (weitermachen mit Schritt 4.)<br> 5.1 Der User kann zusätzliche Keywords eingeben um die Suche einzugrenzen. **!!!Nicht implementiert!!!** <br> 5.1.1 Das System grenzt die Suche ein und gibt erneut zutreffende Dokumente aus, zu denen beide Keywords passen.|
| Sub-Variations     | 4. Das System gibt alle Dokumente aus, wenn kein Keyword eingegeben wird.<br> 5. Der User kann mehrere Dokumente auswählen. **!!!Dieser Punkt wird gestrichen!!!** |
| Related Information | Performance Requirement: Das System soll die Suche innerhalb von 2 Minuten abgeschlossen haben.                           |

* Primary Usecase "Datei öffnen":

| Name | #3 Datei öffnen |
|------|----------------|
| Goal | Öffnet ein Dokument mit dem jeweiligen Programm und zeigt dieses an. |
| Actors | User: Der Benutzer des Computers. System: Das Programm „DocFinder“. |
| Preconditions | Der User ist registriert und angemeldet und es gibt eine Datei die geöffnet werden soll. **!!!Keine Registrierung und Anmeldung notwendig!!!** |
| Success End Condition | Das Dokument wird auf dem Bildschirm ausgegeben. |
| Failed End Condition | Der User bekommt eine Benachrichtigung, warum das Dokument nicht geöffnet werden konnte. |
| Trigger | Der User klickt auf das zu öffnende Dokument. **!!!Der User tippt in der Konsole auf die 2!!!** |
| Main Success Scenario | 1. Der User klickt auf die Datei, die geöffnet werden soll. **!!!Der User tippt in der Konsole auf die 2!!!** <br> 2. Das System öffnet die Datei mit dem passenden Programm. **!!!2. Der User muss den Namen vom Dokument eingeben!!!** <br> 3. Das System zeigt die Datei auf dem Bildschirm an. |
| Extensions | 2.1 Das System hat keine Datei die den Anforderungen entspricht **!!!hier wurde was verändert!!!**. <br> 2.1.1 Das System benachrichtigt den User, dass die Datei nicht geöffnet werden konnte. |
| Sub-Variations | 2. Das System hat mehrere Programme mit der eine Datei geöffnet werden kann. Dem Benutzer wird eine Liste von Programmen angezeigt mit der die Datei geöffnet werden kann. **!!!Dem User wird keine Liste angezeigt**!!! |
| Related Information| Alle Dokumente sollten mit einem Programm vom System geöffnet werden können. Performance Requirement  Das System soll die Datei in weniger als 5 Sekunden öffnen. |

* Primary Usecase "Datei löschen":

| Name | #4 Datei löschen |
| --- | --- |
| Goal | Löscht ein Dokument, welches nicht mehr gespeichert werden soll. |
| Actors | User: Der Benutzer des Computers. System: Das Programm „DocFinder“. |
| Preconditions | Der User ist registriert und angemeldet und es gibt eine Datei die gelöscht werden soll. **!!!Keine Registrierung und Anmeldung notwendig!!!** |
| Success End Condition | Das Dokument wird aus dem System gelöscht. |
| Failed End Condition | Der User bekommt eine Benachrichtigung, dass das Dokument nicht gelöscht werden konnte. **!!!Datei wird nicht gelöscht!!!** |
| Trigger | Der User klickt auf den "Dokument löschen"-Button. **!!!Der User tippt in der Konsole die 4**!!! |
| Main Success Scenario | 1. Der User klickt auf die Datei, die gelöscht werden soll. **!!!1. Der User tippt in der Konsole die 4!!!**<br> 2. Der User klickt auf den "Dokument löschen"-Button. **!!!2. Das System verlangt die Nummer des Dokuments, das gelöscht werden soll!!!** <br> 3. Das System fragt nach einer Bestätigung, ob die Datei wirklich gelöscht werden soll.<br> 4. Der User bestätigt den Löschvorgang.<br> 5. Das System entfernt das Dokument aus dem System. **!!!Das System gibt dem User eine Benachrichtigung aus, dass das Dokument erfolgreich aus dem System gelöscht wurde!!!** |
| Extensions | 4.1 Der User verweigert den Löschvorgang.<br> 4.1.1 Das System bricht den Löschvorgang ab und benachrichtigt den User, dass der Löschvorgang abgebrochen wurde.<br> 5.1 Das Dokument kann nicht gelöscht werden. **!!!5.1 User gibt Zahl an welches nicht im Wertebereich liegt**!!!<br> 5.1.1 Das System benachrichtigt den User, dass die Datei nicht gelöscht werden konnte. **!!!Nutzer wird aufgefordert eine neue Zahl einzugeben!!!** |
| Sub-Variations | 1: Der User kann mehrere Dokumente zum Löschen auswählen. **!!!Der User kann maximal nur ein Dokument gleichzeitig löschen!!!** |
| Related Information | Quality Requirement: Das System soll das Dokument rückstandslos vom gesamten System löschen. |


# Auflistung wichtigster Qualitätsanforderungen
Die App soll einfach zu bedienen sein. Die App sollte zu 99,99 % der Zeit funktionieren. Die App sollte kein klassisches Datenbanksystem verwenden. Alle gängigen Datentypen sollten hinzugefügt werden können. Alle gängigen Datentypen sollten geöffnet werden können. Der Zugriff auf die Informationen sollte in wenigen Sekunden erfolgen. Das System sollte den User vor falscher Bedienung schützen.


# User Stories

* **User Story Primary Cause "Add document" :**

As a user i want to add documents so i can find them when i need them.

Acceptance Criteria:
A upload button is needed to make sure the document is being uploaded.
Notification after the document has been uploaded successfully.


* **User Story Primary Cause "Search document" :**

As a user i want to have a search function so that I can find my documents.

Acceptance Criteria:
Keywords to search for.
A searchbar where I can type in my search-request.


* **User Story Primary Cause "Register account" :**

As a user i want to create an account so that i can manage my documents.

Acceptance Criteria:
Personal data of the user is saved.
The user can now upload documents.

* **User Story Primary Cause "Delete documents" :**


As a user, I want to delete documents that are no longer needed or have been saved in error.

Acceptance Criteria:
A delete button is needed to ensure that the document is deleted.
Notification after the document has been successfully deleted.