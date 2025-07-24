Ova stranica opisuje organizaciju paketa i fajlova u projektu IntelliJ IDEA plugina. Projektna struktura je osmišljena tako da omogući jasno razdvajanje odgovornosti i lakše održavanje.


src
└── main
    ├── kotlin
    │   └── edu
    │       └── raf
    │           └── plugins
    │               └── teacher
    │                   ├── config
    │                   │   └── Config.kt
    │                   ├── models
    │                   │   └── Comment.kt
    │                   ├── observer
    │                   │   ├── Publisher.kt
    │                   │   └── Subscriber.kt
    │                   ├── services
    │                   │   └── CommentService.kt
    │                   ├── ui
    │                   │   └── CommentsView.kt
    │                   └── utils
    │                       └── ConstantsUtil.kt
    ├── resources
    │   ├── config
    │   │   └── plugin-config.json
    │   ├── image_urls
    │   │   └── icon.png
    │   └── META-INF
    │       └── plugin.xml
└── test
    └── kotlin
        └── edu
            └── raf
                └── plugins
                    └── teacher
                        └── services
                            └── CommentServiceTest.kt
📂 Objašnjenje paketa
config
Sadrži konfiguracione klase i konstante koje se koriste širom projekta. Na primer, Config.kt definiše početne vrednosti, putanje ili druge konfigurisane opcije.

models
U ovom paketu nalaze se data klase koje predstavljaju podatke, kao što su Comment, User, itd.

observer
Implementacija Observer šablona dizajna. Uključuje interfejse i klase kao što su Publisher.kt i Subscriber.kt, koje omogućavaju obaveštavanje komponenti o promenama stanja.

services
Sloj poslovne logike — ovde se implementiraju funkcionalnosti kao što su čitanje/pisanje fajlova, rad sa mrežom, ili obrada komentara (CommentService.kt).

ui
Sadrži sve što je vezano za korisnički interfejs (UI), uključujući panele, dijaloge, prikaze i druge komponente koje komuniciraju sa korisnikom (npr. CommentsView.kt).

utils
Pomoćne klase i funkcije koje olakšavaju rad u drugim delovima sistema. ConstantsUtil.kt može sadržati globalne konstante.

📁 resources folder
resources/config
Spoljni konfiguracioni fajlovi, kao što je plugin-config.json, koji se mogu menjati bez potrebe za rekompajliranjem koda.

resources/image_urls
Sadrži slike i ikone koje plugin koristi u interfejsu.

resources/META-INF/plugin.xml
Glavni manifest plugina koji IntelliJ koristi za registrovanje vašeg plugina — definiše ime, verziju, komponente i akcije.

