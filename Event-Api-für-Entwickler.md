# Die Event API
Um an die Daten der Events zu gelangen, lässt sich die Event API nutzen. Per Url lässt sich bequem eine Abfrage einrichten. 
Als Antwort bekommt man vom Server die Event Daten im JSON Format.

Alle Parameter sind optional und können benutzt werden um die Events zu filtern:

### Parameter mit dem Datentyp "array"
**eventType:** "tour", "course", "generalEvent", "lastMinuteTour"
Zeige den Titel aller zukünftigen Touren und Last Minute Touren.
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&eventType[]=lastMinuteTour&fields[]=title

**organizers:** Id der OG oder Gruppe
Zeige den Titel aller zukünftigen Touren der OG/Gruppe mit ID 6
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&organizers[]=6&fields[]=title

**arrIds** Id des Events
Zeige Touren der Events mit id 2 und id 3: 
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&arrIds[]=2&arrIds[]=3&fields[]=title

**year** Jahreszahl
Zeige Touren des Jahres 2019
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&year=2019&fields[]=title

### Parameter mit dem Datentyp "string"
**searchterm** Volltextsuche
Zeige den Titel aller zukünftigen Touren mit dem Suchbegriff "Pilatus"
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&searchterm=Pilatus+Klettern&fields[]=title

**dateStart** Startdatum im Format YYYY-mm-dd
Zeige den Titel aller Touren ab 2018-12-19
https://www.sac-pilatus.ch/ajaxEventApi/getEventList?eventType[]=tour&startDate=2019-12-19&fields[]=title

organizers, tourType, courseType, courseId, year, dateStart, searchterm, eventId, courseId, arrIds
organizers, tourType, courseType, courseId, year, dateStart, searchterm, eventId, courseId, arrIds
organizers, tourType, courseType, courseId, year, dateStart, searchterm, eventId, courseId, arrIds
