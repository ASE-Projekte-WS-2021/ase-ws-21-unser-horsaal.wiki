## Ausgangssituation

Wir entwickeln eine Social-Media-Applikation. In solch einer Anwendung können sich Nutzer einen Account anlegen, ein Profil anlegen, mit anderen Usern Nachrichten und Bilder austauschen usw. Welche Daten dabei gespeichert und verwendet werden, hängt dabei zunächst vom Design der Applikation ab und ferner von Willen des Nutzers seine Daten zu teilen. 

In unserem Fall möchte man bereits während der Entwicklung der App Daten haben, um gewisse Funktionen wie die Befüllung eines Chatadapters zu testen oder die Usability zu evaluieren.

In diesem Guide zeigen wir im ersten Schritt wie man eine große Anzahl an fiktiven Profilen generiert. Zusätzlich zeigen wir, wie man komplexere Datenstrukturen wie Nachrichten mit Relationen zwischen Nutzern erzeugt. Zur Visualisierung benutzen wir den Nachrichtendienst `Twitter`, als Skriptsprache `NodeJS` und `Firebase Firestore Database`, um Daten zu persistieren.

## Wieso benötigen wir Testdaten?

Zusätzlich zur Erstellung von Unit und Integration Tests ist es notwendig Testdaten zu generieren. Diese liefern den Test Cases, während der Ausführung, Input. So verhält sich beispielsweise ein Nachrichtenadapter für Tweets **mit** Daten (siehe rote 1) anders, als **ohne** Daten (siehe rote 2). Außerdem sind sie nötig, um erwartete Funktionen zu verifizieren und unerwartete, fehlerhafte oder ungewöhnliche Szenarien zu testen.

![Untitled](https://user-images.githubusercontent.com/46536619/151672915-612c341d-e98f-4f8b-8027-78470bf637ca.png)

Testdaten sollten dabei so verschieden wie möglich sein, bei optionalen Parametern variieren und demnach auch in großer Anzahl vorhanden sein. Damit sollen Test Cases möglichst alle Szenarien abdecken und die Qualität der Applikation gewährleisten.

## Wie sollen die Testdaten aussehen?

Bei der Erstellung von Testdaten geht es nicht darum 2 oder 3 Profile mit jeweils 1 oder 2 Tweets manuell zu erstellen. Stattdessen wollen wir fiktive Nutzer erstellen, Relationen zwischen den Nutzern etablieren und von ihnen erzeugte kreierte Inhalte inklusive Bildern, Videos, etc. erzeugen. Und das im Maßstab von mehreren hundert Nutzern und einer variierenden Anzahl an Followers, Followings, Tweets, Replies etc.

In der folgenden Graphik wird gezeigt wie ein Profil und ein Tweet aufgebaut ist und wie die Relation zwischen Nutzern aussieht.

```sql
-- < one-to-many; - one-to-one; > many-to-one
Table Profile {
  id int [primary key, increment]
  name varchar
  username varchar
  createdAt timestamp
  email varchar
  country varchar
  birthDate date
  description varchar
  location varchar
  avatar varchar
  tweets Tweet [ref: < Tweet.id]
  following Profile [ref: < Profile.id]
  followers Profile [ref: < Profile.id]
}

Table Tweet {
  id int [primary key, increment]
  createdById Profile [ref: - Profile.id]
  tweet varchar
  likeCount int
  likeById int [ref: < Profile.id]
  replyCount int
  replyById Tweet [ref: < Tweet.id]
  parentTweet Tweet [ref: - Tweet.id]
}
```
[Link zum Diagramm](https://dbdiagram.io/d/61f5ac7785022f4ee50fc71b)

## Gibt es bereits bestehende Tools? Was sind die Nachteile von Online-Tools?

--todo

## In welchen Formaten werden Daten gespeichert?

--todo

## Wie werden Testdaten generiert?

Mit der Skriptsprache `NodeJS` lassen sich zu der gezeigten Datenstruktur `Profile` mit einem `package` wie [faker](https://github.com/faker-js/faker) in kurzer Zeit sehr viele randomisierte Daten für die Nutzerprofile erstellen. Die Daten werden vorerst nicht gespeichert. Im nächsten Schritt (Generierung von Tweets inkl Relationen) werden die Daten in Firebase gespeichert.

```javascript
--todo
```

## Beispiel wie Tweets mit Relationen generiert werden