## 1. Ausgangssituation

Wir entwickeln eine Social-Media-Applikation. In solch einer Anwendung können sich Nutzer einen Account anlegen, ein Profil anlegen, mit anderen Usern Nachrichten und Bilder austauschen usw. Welche Daten dabei gespeichert und verwendet werden, hängt dabei zunächst vom Design der Applikation ab und ferner von Willen des Nutzers seine Daten zu teilen. 

In unserem Fall möchte man bereits während der Entwicklung der App Daten haben, um gewisse Funktionen wie die Befüllung eines Chatadapters zu testen oder die Usability zu evaluieren.

In diesem Guide zeigen wir im ersten Schritt wie man eine große Anzahl an fiktiven Profilen generiert. Zusätzlich zeigen wir, wie man komplexere Datenstrukturen wie Nachrichten mit Relationen zwischen Nutzern erzeugt. Zur Visualisierung benutzen wir den Nachrichtendienst `Twitter`, als Skriptsprache `NodeJS` und `Firebase Firestore Database`, um Daten zu persistieren.

## 2. Wieso benötigen wir Testdaten?

Zusätzlich zur Erstellung von Unit und Integration Tests ist es notwendig Testdaten zu generieren. Diese liefern den Test Cases, während der Ausführung, Input. So verhält sich beispielsweise ein Nachrichtenadapter für Tweets **mit** Daten (siehe rote 1) anders, als **ohne** Daten (siehe rote 2). Außerdem sind sie nötig, um erwartete Funktionen zu verifizieren und unerwartete, fehlerhafte oder ungewöhnliche Szenarien zu testen.

![Untitled](https://user-images.githubusercontent.com/46536619/151672915-612c341d-e98f-4f8b-8027-78470bf637ca.png)

Testdaten sollten dabei so verschieden wie möglich sein, bei optionalen Parametern variieren und demnach auch in großer Anzahl vorhanden sein. Damit sollen Test Cases möglichst alle Szenarien abdecken und die Qualität der Applikation gewährleisten.

## 3. Welche Tools gibt es um Testdaten zu generieren?

Im Gegensatz zu Twitter haben wir nicht den Luxus und können auf Livedata von Millionen Nutzerprofilen und Tweets zurückgreifen. Stattdessen müssen wir uns auf Generatoren bzw. bestehende APIs verlassen. Einige Beispiele hierfür:

1. Websites (z.b. https://www.onlinedatagenerator.com/, https://generatedata.com/)
* über ein GUI lassen sich beliebige Eigenschaften hinzufügen
* Daten können in mehreren Formaten wie CSV, JSON, SQL, XML, etc. gespeichert werden
* Relationen zwischen mehreren Datenstrukturen sind allerdings nicht realisierbar

2. public APIs (z.b. https://random-data-api.com/, https://fakerapi.it/en) oder libraries (z.b. https://github.com/faker-js/faker)
* APIs können direkt in ein Skript eingebunden werden
* wiederverwendbar und erweiterbar
* Daten können direkt in die Datenbank gespeichert werden
* innerhalb des Skript können Relationen zwischen Tabellen/Datenstrukturen realisiert werden (hierbei hilft z.b. https://www.prisma.io/)
* bei einem Reset der Datenbank zwecks Umstrukturierung können Daten teilweise automatisiert und schneller wieder erstellt werden

## 4. Wie sollen die Testdaten aussehen?

Bei der Erstellung von Testdaten geht es nicht darum 2 oder 3 Profile mit jeweils 1 oder 2 Tweets manuell zu erstellen. Stattdessen wollen wir fiktive Nutzer erstellen, Relationen zwischen den Nutzern etablieren und von ihnen erzeugte kreierte Inhalte inklusive Bildern, Videos, etc. erzeugen. Und das im Maßstab von mehreren hundert Nutzern und einer variierenden Anzahl an Followers, Followings, Tweets, Replies etc.

In der folgenden Graphik wird mit [DBML](https://www.dbml.org/docs/) gezeigt wie ein Profil und ein Tweet aufgebaut sein können und wie Relationen in Tweets dargestellt werden. 

```sql
// < one-to-many; - one-to-one; > many-to-one
Table Profile {
  id varchar [primary key, unique, increment, not null]
  name varchar [unique, not null]
  createdAt timestamp [not null]
  email varchar [unique, not null]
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
  id varchar [primary key, unique, increment, not null]
  createdById Profile [ref: - Profile.id, not null]
  createdAt timestamp [not null]
  tweet varchar [not null]
  likeCount int
  likeById Profile [ref: < Profile.id]
  replyCount int
  replyById Tweet [ref: < Tweet.id]
  parentTweet Tweet [ref: - Tweet.id]
}
```

![Twitterdummy](https://user-images.githubusercontent.com/46536619/151709416-7e3f4b2c-b22f-4d19-a52b-49cc49c19e93.png)


[Link zum Diagramm](https://dbdiagram.io/d/61f5ac7785022f4ee50fc71b)

## 5. In welchen Formaten werden Daten gespeichert?

Übliche Datenformate sind CSV, JSON, XML und SQL, wenn Daten über Onlinegeneratoren erstellt werden. Werden Testdaten mit einem Skript erstellt können sie auch direkt in einer Datenbank gespeichert werden.

## 6. Wie werden Testdaten generiert?

Mit der Skriptsprache `NodeJS` lassen sich zu der gezeigten Datenstruktur `Profile` mit einem `package` wie [faker](https://github.com/faker-js/faker) in kurzer Zeit sehr viele randomisierte Daten für die Nutzerprofile erstellen. Die Daten werden vorerst nicht gespeichert. Wir erstellen zwei zufällige Nutzer ohne Tweets, Followers oder Followings. Den optionalen Parametern haben wir noch keine Beachtung geschenkt.

```javascript
const faker = require("@faker-js/faker")

const users = []
const numberOfUsers = 2

for (let i = 0; i < numberOfUsers; i++) {
    const name = faker.name.findName()

    users.push({
        id: faker.datatype.uuid(),
        name: name,
        username: name,
        createdAt: faker.date.past(),
        email: `${name.replace(/ /g,'.')}@mail.org`,
        country: faker.address.country(),
        birthDate: faker.date.past(18),
        description: faker.lorem.paragraph(),
        location: faker.address.cityName(),
        avatar: faker.image.avatar(),
        tweets: [],
        following: [],
        followers: [],
    }) 
}

console.log(users)
```

### Output über das Terminal:

```bash
micha $: node script.js
[
  {
    id: '63c16d71-2a68-40cb-bcc1-f1308fc2bc7d',
    name: 'Miranda Schaden',
    username: 'Miranda Schaden',
    createdAt: 2021-07-24T10:57:48.304Z,
    email: 'Miranda.Schaden@mail.org',
    country: 'Croatia',
    birthDate: 2013-09-20T18:17:05.889Z,
    description: 'Consequatur alias numquam possimus sequi nam perferendis aut ullam quam. Odio eaque eaque odit atque. Explicabo maxime autem modi iusto.',
    location: 'Findlay',
    avatar: 'https://cloudflare-ipfs.com/ipfs/Qmd3W5DuhgHirLHGVixi6V76LhCkZUz6pnFt5AJBiyvHye/avatar/1044.jpg',
    tweets: [],
    following: [],
    followers: []
  },
  {
    id: 'c4a237d9-5a39-47e9-9c96-f63405a8d465',
    name: 'Mrs. Kathleen Larson',
    username: 'Mrs. Kathleen Larson',
    createdAt: 2021-11-10T14:56:35.113Z,
    email: 'Mrs..Kathleen.Larson@mail.org',
    country: 'Uruguay',
    birthDate: 2010-04-04T07:06:24.442Z,
    description: 'Autem praesentium quibusdam aspernatur non fuga. Nihil repudiandae cum ex temporibus et. Blanditiis voluptatem vero nihil commodi iusto porro quisquam vitae recusandae. Tempora error totam. Modi repudiandae sapiente dolorem id.',
    location: 'Norfolk',
    avatar: 'https://cloudflare-ipfs.com/ipfs/Qmd3W5DuhgHirLHGVixi6V76LhCkZUz6pnFt5AJBiyvHye/avatar/875.jpg',
    tweets: [],
    following: [],
    followers: []
  }
]

```
Der gespeicherte Avatar zum ersten Nutzer ist nicht passend zum Geschlecht. Hier sehen wir Grenzen des `packages`. 

![avatar](https://cloudflare-ipfs.com/ipfs/Qmd3W5DuhgHirLHGVixi6V76LhCkZUz6pnFt5AJBiyvHye/avatar/1044.jpg)

## 7. Fortgeschrittenes Beispiel

Wir haben nun gesehen wie man mit einer Skriptsprache zufällige Daten erstellt. In diesem Schritt werden wir nun mehrere hundert Nutzer erstellen, welche zum Testen aller Szenarien unserer Applikation dienen sollen. Demnach sollen bei optionalen Eigenschaften wie `location`, `birthday`, `description` usw. auch leere Werte vorhanden sein. Bei fehlendem Avatar soll auf einen Standardavatar zurückgegriffen werden. Und zusätzlich sollen Relationen zwischen Profilen über `Followers`, `Followings` und `Tweets` hergestellt werden. Außerdem zeigen wir noch wie die Daten in Firebase überführt werden können.

### 1. Erstellen eines neuen NodeJS Projekts

Zunächst legen wir uns ein neues `NodeJS` Projekt und installieren alle nötigen `packages`. Wir benutzen den Packagemanager `yarn`; alternativ kann man auch `npm` oder `pnpm` nutzen. Die Terminal Befehle funktionieren teilweise nur für MacOS und Linux. Das [VS-Code CLI](https://code.visualstudio.com/docs/editor/command-line) muss installiert werden.

```bash
# Wir erstellen ein Standardprojekt, ...
$ yarn init -y

# installieren alle nötigen packages, ...
$ yarn add @faker-js/faker firebase-admin uuid

# erstellen ein JavaScript File, ...
$ touch script.js

# und öffnen VS-Code mit dem CLI
$ code .

```

### 2. Erstellung eines Service Accounts für Firebase Admin SDK

Im nächsten Schritt laden wir uns die Daten für einen Serviceaccount herunter, um auf Cloud Firestore zugreifen zu können. Die JSON Datei ziehen wir in das Rootverzeichnis unseres NodeJS Projekts. Außerdem müssen wir ein Cloud Firestore Projekt anlegen.

![Screenshot 2022-01-30 at 14 31 35](https://user-images.githubusercontent.com/46536619/151702016-1e7c9e62-fea4-41aa-b237-d13ef8db763c.png)

![Screenshot 2022-01-30 at 14 35 06](https://user-images.githubusercontent.com/46536619/151702019-d7185301-f00d-4aed-8394-fc205074fc3a.png)


### 3. Verknüpfung Code und Firebase

`Firebase Admin SDK` verwendet `Promises` bzw. `await`, weswegen wir unser Projekt mit einer immediately invoked function expression (IIFE) wrappen. [API Dokumentation Cloud Firestore](https://firebase.google.com/docs/firestore)

Hier ein Beispiel wie das grundlegend funktioniert:

```JavaScript
(async function(){
    const { initializeApp, cert } = require('firebase-admin/app');
    const { getFirestore } = require('firebase-admin/firestore');
    const serviceAccount = require('./serviceAccountKey.json'); // Hier richtigen Pfad zum private Key angeben

    initializeApp({
        credential: cert(serviceAccount)
    });

    const db = getFirestore();

    // Erstellt ein neues Dokument in der Kollektion Profile mit der ID ada
    const ref = db.collection('profile').doc('ada')

    // Fügt ein Nutzerprofil hinzu
    await ref.set({
        first: 'ada',
        last: 'lovelace',
        born: 1815
    })
}())

```


```bash
# Ausführen des Skripts im Terminal
$ node script.js
```

In der Console von `Firebase Firestore Database` können wir dann auch gleich sehen, dass die Daten gespeichert wurden, nachdem wir das Skript ausgeführt haben.

![Screenshot 2022-01-30 at 15 29 29](https://user-images.githubusercontent.com/46536619/151703953-1ade5e73-b396-41d2-ab39-f183eccb8bf4.png)

### 4. Modellierung von Testdaten

Nun erweitern wir zuvor gezeigtes Beispiel. Wir erstellen nun eine Vielzahl an Profilen, Relationen und Tweets. Die Modularität ist durch die Datei config.json gegeben. Hier lassen sich Anzahl der Nutzer, maximale Anzahl an Followers, etc. konfigurieren. Die Struktur von Profil und Tweet ist durch die Model Klassen `profile.js `und `tweet.js` gegeben. Es wird darauf geachtet, dass nur einzigartige `userNames` vorkommen. Dem Nutzer weisen wir zufällig ein volles, leeres oder teilweise gefülltes Profil zu. Anschließend wird jedem Nutzer eine zufällige Anzahl an Followers, Followings und Tweets (inkl. Likes und Replys) zugeteilt.

Folgender Link zeigt die relevanten Files, welche in unserem Beispiel genutzt werden. Der Übersichtshalber haben wir das ganze in ein Gist ausgelagert. Für eigene Zwecke muss noch ein NodeJS project angelegt werden, oben gezeigte packages installiert werden und das Firebase-ServiceAccount-JSON File hinzugefügt werden.

[Scriptfiles zur Erstellung von Profiles und Tweets](https://gist.github.com/vairasza/146446a850d913ef13ea4f98a501ac34)

Das Resultat des Skripts erstellt in `Firebase Cloud Firestore` zwei Dokumente `profiles` und `tweets`. Diese sind einzeln durch den Key abrufbar, welcher der ID im Model entspricht. Da das Skript 1000 Profile und etwa 1,2 Millionen Tweets ausspuckt, haben wir die Daten natürlich nicht hochgeladen, da das das kostenlose Kontingent von Firebase Spark sprengen würde (20k Writes per Day).

## 8. Zusammenfassung

Wir haben gesehen was Testdaten sind, wozu wir sie brauchen, welche Tools es dafür gibt, in welchen Formaten sie vorkommen und wie einfache/komplexere Testdaten generiert werden können. Wir stellen fest, dass sich z.b. Nutzerprofile recht leicht generieren lassen, indem man packages wie `faker-js` nutzt. Für Relationen zwischen Datenstrukturen bedarf es jedoch Eigenaufwand und ein durchdachtes Schema. 