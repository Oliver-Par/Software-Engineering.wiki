Welcome to the Software-Engineering wiki!

System-Tests:


[Part_3_Testing_1.xlsx](https://github.com/Oliver-Par/Software-Engineering/files/12162839/Part_3_Testing_1.xlsx)


Präsentation: 
# Detailed Primary Use Case
* Primary Usecase "Füge Dokumente hinzu":
<html>
<body>
<!--StartFragment-->

Name | #1 Füge Dokumente hinzu
-- | --
Goal | Das vom User ausgewählte Dokument wird im System hinzugefügt.
Actors | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.
Preconditions | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet. Ein Dokument ist digital auf dem Computer vorhanden.
Success End Condition | Das Dokument ist mit den angegebenen Keywords im System gespeichert. Eine Benachrichtigung wird vom System ausgegeben, dass das Dokument erfolgreich angelegt wurde.
Failed End Condition | Das System legt kein Dokument an und kein Keyword-Formular. Des Weiteren benachrichtigt das System den User, dass das Anlegen des Dokuments erfolglos war.
Trigger | Der User benutzt den „Dokument anlegen“ Button.
Main Success Scenario | 1. Der User klickt auf „Dokument anlegen“.<br> 2. Das System fordert vom Nutzer, dass ein Dokument zum Hochladen ausgewählt wird.<br> 3. Der User wählt das Dokument aus, das angelegt werden soll.<br> 4. Das System erstellt ein Formular, in dem der User zugehörige Keywords dem Dokument hinzufügen kann.<br> _5. Der User gibt die gewünschten Keywords ein, die von einem „;“ geteilt werden._<br> _6. Der User klickt auf den „Fertig“-Button, wenn er mit seiner Eingabe zufrieden ist._<br> 7. Das System legt das Dokument mit dem dazugehörigen Formular im System ab. <br> 8. Das System benachrichtigt den User, dass das Anlegen des Dokuments erfolgreich war.
Extensions | 5.1 Wenn der User keine Keywords haben möchte, kann er das Eingabefeld frei lassen.<br> 5.1.1 Das System speichert den Titel des Dokuments als Keyword. (weitermachen mit Schritt 6.)<br> 7.1 _Das System kann das Dokument nicht anlegen, falls das Dokument geöffnet ist._<br> _7.1.1 Das System informiert den User, dass das Anlegen nicht stattfinden kann, da das Dokument geöffnet ist._
Sub-Variations | `3. Der User sucht ein Dokument per Drag and Drop aus.`
Related Information | Performance Requirement: Das System soll das Anlegen innerhalb von 2 Minuten abgeschlossen haben. Das System soll dem User immer eine Information schicken, warum das Anlegen nicht erfolgreich war.

<!--EndFragment-->
</body>
</html>


* Primary Usecase "Datei suchen":

| Name               | #2 Suche Dokumente                                                                                                      |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| Goal               | User findet das Dokument, welches er sucht.                                                                                |
| Actors             | User: Der Benutzer des Computers. System: Das Programm „Docfinder“.                                                       |
| Preconditions     | Das Programm ist vollständig installiert. Der User ist registriert und angemeldet.                                        |
| Success End Condition | Dem User wird das Dokument welches er gesucht hat angezeigt.                                                    |
| Failed End Condition | Das System zeigt keine Dokumente an und benachrichtigt den User, dass die Keywords auf kein Dokument zutreffen. |
| Trigger            | _Der User benutzt die Suchleiste._                                                                                           |
| Main Success Scenario| 1. Der User klickt auf die Suchleiste.<br> 2. Das System erwartet eine Eingabe.<br> 3. Der User gibt Keywords ein, die zu seinem gesuchten Dokument passen.<br> 4. Das System gibt, wenn vorhanden, passende Dokumente aus, die zu den Keywords passen.<br> 5. Der User wählt das gesuchte Dokument aus. |
| Extensions         | 3.1 Der User kann ein oder mehrere Keywords eingeben. (weitermachen mit Schritt 4.)<br> 5.1 Der User kann zusätzliche Keywords eingeben um die Suche einzugrenzen.<br> 5.1.1 Das System grenzt die Suche ein und gibt erneut zutreffende Dokumente aus, zu denen beide Keywords passen.|
| Sub-Variations     | 4. Das System gibt alle Dokumente aus, wenn kein Keyword eingegeben wird.<br> 5. Der User kann mehrere Dokumente auswählen.  |
| Related Information | Performance Requirement: Das System soll die Suche innerhalb von 2 Minuten abgeschlossen haben.                           |
