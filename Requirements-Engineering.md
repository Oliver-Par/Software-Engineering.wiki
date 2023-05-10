# Stake Holder Analyse 
Gruppe | Einfluss | Interesse | Anforderungen

Patienten | hoher Einfluss | hohes Interesse | Alle Informationen sollen in einem Programm aufgelistet sein / Auf die Informationen sollte schnell zugegriffen werden / Dateien können eingescannt werden bzw. digitale Dateien hinzufügen / Mit Hilfe von Schlagwörter kann gesucht werden (sinnvolle Struktur) / der PC soll automatisch das passende Programm nutzen um die Datei zu öffnen
Ärzte | hoher Einfluss | niedriges Interesse | ---
IT-Team | hoher Einfluss | mittleres Interesse | Daten sollen in keinem "klassischen" Datenbanksystem gespeichert werden / Eingescannte Dateien sollen als PDF gespeichert werden
Staat | hoher Einfluss | hohes Interesse | Steuerzahlungen / Patienteninformationen sollen sicher gespeichert sein

# Use Case Diagramm

![image](https://github.com/Oliver-Par/Software-Engineering/assets/101823821/a9afa066-460a-4758-9f1e-45194270ad09)

# Detailed Primary Use Case
Primary Usecase "Füge Dokumente hinzu":
<html>
<body>
<!--StartFragment-->

Name | #1 Füge Dokumente hinzu
-- | --
Goal | Das vom User ausgewählte Dokument wird im System hinzugefügt.
Actors | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.
Preconditions | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet. Ein Dokument ist digital auf dem Computer vorhanden.
Success End Condition | Das Dokument liegt im System mit den angegebenen Keywords. Eine Benachrichtigung wird vom System ausgegeben, dass das Dokument erfolgreich angelegt wurde.
Failed End Condition | Das System legt kein Dokument an und keine Keyword-Formular. Des Weiteren benachrichtigt das System den User, dass das Anlegen des Dokuments erfolglos war.
Trigger | Der User benutzt den „Dokument anlegen“ Button.
Main Success Scenario | 1. Der User klickt auf „Dokument anlegen“.<br> 2. Das System erwartet jetzt, dass ein Dokument ausgesucht werden soll.<br> 3. Der User sucht ein Dokument aus durchs Anklicken, welches angelegt werden soll.<br> 4. Das System erstellt ein Formular, in dem der User zugehörige Keywords dem Dokument hinzufügen kann.<br> 5. Der User gibt beliebig viele Keywords hinzu, die von einem „;“ geteilt werden.<br> 6. Der User klickt auf „Fertig“, wenn er mit seiner Eingabe zufrieden ist.<br> 7. Das System legt das Dokument mit dem dazugehörigen Formular im System ab. Und benachrichtigt den User, dass das Anlegen erfolgreich war.
Extensions | 5.1 Der User kann auch keine Keywords hinzufügen.<br> 5.1.1 Das System gibt dem Dokument den Titel als Keyword. (weitermachen mit Schritt 6.)<br> 7.1 Das System kann die Dokumente nicht anlegen, da das Dokument geöffnet ist.<br> 7.1.1 Das System informiert den User, dass das Anlegen nicht stattfinden kann, da das Dokument geöffnet ist.
Sub-Variations | 3. Der User sucht ein Dokument per Drag and Drop aus.
Related Information | Performance Requirement: Das System soll das Anlegen innerhalb von 2 Minuten abgeschlossen haben. Das System soll dem User immer eine Information schicken, warum das Anlegen nicht erfolgreich war.

<!--EndFragment-->
</body>
</html>


Primary Usecase "Datei suchen":

| Name               | #2 Suche Dokumente                                                                                                      |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| Goal               | User findet das Dokument, welches er sucht.                                                                                |
| Actors             | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.                                                       |
| Preconditions     | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet.                                        |
| Success End        | Condition Dem User wird das Dokument welches er gesucht hat angezeigt.                                                    |
| Failed End         | Condition Das System zeigt keine Dokumente an und benachrichtigt den User, dass die Keywords auf kein Dokument zutreffen. |
| Trigger            | Der User benutzt die Suchleiste.                                                                                           |
| Main Success       | Scenario 1. Der User klickt auf die Suchleiste.<br> 2. Das System erwartet jetzt eine Eingabe.<br> 3. Der User gibt Keywords ein die zu seinem gesuchten Dokument passen.<br> 4. Das System gibt, wenn vorhanden, passende Dokumente aus die zu den Keywords passen.<br> 5. Der User wählt das gesuchte Dokument aus. |
| Extensions         | 3.1 Der User kann ein oder mehrere Keywords eingeben. (weitermachen mit Schritt 4.)<br> 5.1 Der User kann zusätzliche Keywords eingeben um die Suche einzugrenzen.<br> 5.1.1 Das System grenzt die Suche ein und gibt erneut zutreffende Dokumente aus wo beide Keywords passen. |
| Sub-Variations     | 4. Das System gibt alle Dokumente aus, wenn kein Keyword eingegeben wird.<br> 5. Der User kann mehrere Dokumente auswählen.  |
| Related Information | Performance Requirement: Das System soll die Suche innerhalb von 2 Minuten abgeschlossen haben.                           |

Primary Usecase "Datei öffnen":

| Name | #3 Datei öffnen |
|------|----------------|
| Goal | Öffnet ein Dokument mit dem jeweiligen Programm und zeigt dieses an. |
| Actors | User: Der Benutzer des Computers. System: Das Programm „DocFinder“. |
| Preconditions | Der User ist registriert und angemeldet und es gibt eine Datei die geöffnet werden soll. |
| Success End Condition | Das Dokument wird auf dem Bildschirm ausgegeben. |
| Failed End Condition | Der User bekommt eine Benachrichtigung, warum das Dokument nicht geöffnet werden konnte. |
| Trigger | Der User klickt auf das zu öffnende Dokument. |
| Main Success Scenario | 1. Der User klickt auf die Datei, die geöffnet werden soll.<br> 2. Das System öffnet die Datei mit dem passenden Programm.<br> 3. Das System zeigt die Datei auf dem Bildschirm an. |
| Extensions | 2.1 Es gibt kein Programm mit der die Datei geöffnet werden kann.<br> 2.1.1 System Benachrichtigt User, dass Datei nicht geöffnet werden konnte. |
| Sub-Variations | 2. Das System hat mehrere Programme mit der eine Datei geöffnet werden kann. Dem Benutzer wird eine Liste von Prgrammen angezeigt mit der die Datei geöffnet werden kann. |
| Related Informations | Alle Dokumente sollten mit einem Programm vom System geöffnet werden können. Performance Requirement  Das System soll die Datei in weniger als 5 Sekunden öffnen. |

Primary Usecase "Datei löschen":

| Name | #4 Datei löschen |
| --- | --- |
| Goal | Löscht ein Dokument, welches nichtmehr gespeichert werden soll. |
| Actors | User: Der Benutzer des Computers. System: Das Programm „DocFinder“. |
| Preconditions | Der User ist registriert und angemeldet und es gibt eine Datei die gelöscht werden soll. |
| Success End Condition | Das Dokument wird gelöscht. |
| Failed End Condition | Der User bekommt eine Benachrichtigung, dass das Dokument nicht gelöscht werden konnte. |
| Trigger | Der User klickt auf den Löschbutton. |
| Main Success Scenario | 1. Der User klickt auf die Datei, die gelöscht werden soll.<br> 2. Der User klickt auf den Löschbutton.<br> 3. Das System fragt nach einer Bestätigung, ob die Datei wirklich gelöscht werden soll.<br> 4. Der User bestätigt den Löschvorgang.<br> 5. Das System entfernt das Dokument aus dem System. |
| Extensions | 4.1 Der User verweigert den Löschvorgang.<br> 4.1.1 Das System bricht den Löschvorgang ab und benachrichtigt den User, dass der Löschvorgang abgebrochen wurde.<br> 5.1 Das Dokument kann nicht gelöscht werden.<br> 5.1.1 System Benachrichtigt User, dass Datei nicht gelöscht werden konnte. |
| Sub-Variations | 1 Der User kann mehrere Dokumente zum Löschen auswählen. |
| Related Informations | Quality Requirement: Das System soll das Dokument rückstandslos vom gesamten System löschen. |

<html>
<body>
<!--StartFragment-->

Name | #1 Füge Dokumente hinzu
-- | --
Goal | Das vom User ausgewählte Dokument wird im System hinzugefügt.
Actors | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.
Preconditions | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet. Ein Dokument ist digital auf dem Computer vorhanden.
Success End Condition | Das Dokument liegt im System mit den angegebenen Keywords. Eine Benachrichtigung wird vom System ausgegeben, dass das Dokument erfolgreich angelegt wurde.
Failed End Condition | Das System legt kein Dokument an und keine Keyword-Formular. Des Weiteren benachrichtigt das System den User, dass das Anlegen des Dokuments erfolglos war.
Trigger | Der User benutzt den „Dokument anlegen“ Button.
Main Success Scenario | 1. Der User klickt auf „Dokument anlegen“.<br> 2. Das System erwartet jetzt, dass ein Dokument ausgesucht werden soll.<br> 3. Der User sucht ein Dokument aus durchs Anklicken, welches angelegt werden soll.<br> 4. Das System erstellt ein Formular, in dem der User zugehörige Keywords dem Dokument hinzufügen kann.<br> 5. Der User gibt beliebig viele Keywords hinzu, die von einem „;“ geteilt werden.<br> 6. Der User klickt auf „Fertig“, wenn er mit seiner Eingabe zufrieden ist.<br> 7. Das System legt das Dokument mit dem dazugehörigen Formular im System ab. Und benachrichtigt den User, dass das Anlegen erfolgreich war.
Extensions | 5.1 Der User kann auch keine Keywords hinzufügen.<br> 5.1.1 Das System gibt dem Dokument den Titel als Keyword. (weitermachen mit Schritt 6.)<br> 7.1 Das System kann die Dokumente nicht anlegen, da das Dokument geöffnet ist.<br> 7.1.1 Das System informiert den User, dass das Anlegen nicht stattfinden kann, da das Dokument geöffnet ist.
Sub-Variations | 3. Der User sucht ein Dokument per Drag and Drop aus.
Related Information | Performance Requirement: Das System soll das Anlegen innerhalb von 2 Minuten abgeschlossen haben. Das System soll dem User immer eine Information schicken, warum das Anlegen nicht erfolgreich war.

<!--EndFragment-->
</body>
</html>



# Auflistung wichtigster Qualitätsanforderungen
The App shall be easy to use.
The App should be working 99.99% of the time.
The App should not be using a classic database System.
All common data-types should be able to be added.
All common data-types should be able to be opened.
The information should be accessed in a couple of minutes.



# User Stories

* **User Story Primary Cause "Add document" :**

As a user i want to add documents so i can find them when i need them.

Acceptance Critera:
A upload button is needed to make sure the document is being uploaded.
Notification after the document has been uploaded successfully.


* **User Story Primary Cause "Search document" :**

As a user i want to have a search function so that I can find my documents.

Acceptance Critera:
Keywords to search for.
A searchbar where I can type in my search-request.


* **User Story Primary Cause "Register account" :**

As a user i want to create an account so that i can manage my documents.

Acceptance Critera:
Personal data of the user is saved.
The user can now upload documents.