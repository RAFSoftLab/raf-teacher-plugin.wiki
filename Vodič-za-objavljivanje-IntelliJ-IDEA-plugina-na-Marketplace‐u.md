Ovaj vodič objašnjava korake potrebne za generisanje nove verzije IntelliJ IDEA plugina i njeno objavljivanje na Marketplace-u, omogućavajući korisnicima da preuzmu i ažuriraju vaš plugin.

1. Postavljanje željene verzije u gradle.properties
Prvi korak je definisanje verzije vašeg plugina. Otvorite fajl gradle.properties u korenu vašeg projekta i postavite željenu verziju za pluginVersion promenljivu.

Primer:

pluginVersion = 2.1.0

2. Izgradnja novog ZIP fajla plugina
Nakon što ste definisali verziju, koristite Gradle komandu za izgradnju novog ZIP fajla vašeg plugina. Ovaj ZIP fajl sadrži sve što je potrebno za instalaciju plugina.

Otvorite terminal u korenu vašeg projekta i izvršite sledeću komandu:

./gradlew buildPlugin

Ova komanda će generisati ZIP fajl plugina (npr. nastavnicki-plugin-2.1.0.zip) u build/distributions folderu vašeg projekta.

3. Priprema GitHub repozitorijuma za ažuriranja
Da biste omogućili Marketplace-u da pronađe i preuzme vaš plugin, potrebno je da hostujete ZIP fajl i XML fajl sa informacijama o ažuriranju na GitHubu.

Kreirajte prazan repozitorijum na GitHubu:

Idite na GitHub i kreirajte novi, prazan repozitorijum. Možete ga nazvati, na primer, ime-vas-korisnik.github.io ili nešto slično što će služiti kao host za vaše statičke fajlove.

Primer: https://github.com/zarko-ned/zarko.github.io

Inicijalizujte Git folder:

U lokalnom folderu (koji ne mora biti deo vašeg projekta plugina) inicijalizujte Git repozitorijum. Ovaj folder će sadržati samo izgrađeni ZIP fajl plugina i updatePlugins.xml fajl.

mkdir plugin-updates
cd plugin-updates
git init

Kopirajte izgrađeni ZIP fajl:

Kopirajte generisani ZIP fajl plugina (npr. nastavnicki-plugin-2.1.0.zip iz build/distributions) u ovaj novi plugin-updates folder.

4. Kreiranje updatePlugins.xml fajla
U istom plugin-updates folderu, kreirajte fajl pod nazivom updatePlugins.xml. Ovaj fajl će sadržati metapodatke o vašem pluginu i linkove do ZIP fajlova svake verzije.

Struktura updatePlugins.xml fajla:

<plugins>
  <plugin id="com.raf.nastavnicki"
          url="<URL_GITHUB_REPOZITORIJUMA>/nastavnicki-plugin-2.1.0.zip"
          version="2.1.0"> 
    <name>Nastavnički Plugin - RAF</name>
    <description>Plugin za nastavnike u IntelliJ-u</description>
    <idea-version since-build="241.0" until-build="999.*"/>
    <vendor email="<EMAIL>" url="<SAJT>"><IME></vendor>
  </plugin>
</plugins>

Objašnjenje elemenata:

<plugins>: Korenski element koji sadrži sve definicije plugina.

<plugin id="...">: Jedinstveni identifikator vašeg plugina (mora se podudarati sa plugin ID-jem u vašem plugin.xml fajlu projekta).

url="...": Direktan URL do ZIP fajla vaše verzije plugina na GitHubu. Ovo mora biti raw URL, ne tree URL.

version="...": Broj verzije plugina (mora se podudarati sa pluginVersion iz gradle.properties).

<name>: Puno ime vašeg plugina koje će se prikazivati u Marketplace-u.

<description>: Kratak opis funkcionalnosti plugina.

<idea-version since-build="..." until-build="..."/>: Definiše raspon verzija IntelliJ IDEA koje podržava ova verzija plugina. since-build je minimalna verzija, until-build je maksimalna. 999.* je često korišćena vrednost za "bilo koju buduću verziju".

<vendor email="..." url="...">: Informacije o autoru/prodavcu plugina.

Primer URL-a za GitHub repozitorijum (iz primera):

Ako je vaš GitHub repozitorijum https://github.com/zarko-ned/zarko.github.io, a ZIP fajl se nalazi u nastavnicki folderu unutar tog repozitorijuma, URL bi bio:

https://github.com/zarko-ned/zarko.github.io/raw/main/nastavnicki/nastavnicki-plugin-2.1.0.zip

Važno za nove verzije:

Kada god pravite novu verziju plugina, dodajte novi <plugin> tag unutar <plugins></plugins> sa odgovarajućom verzijom i URL-om do novog ZIP fajla. Stare verzije ostaju u fajlu kako bi korisnici mogli da ih preuzmu ili se vrate na njih.

5. Dodavanje linka do repozitorijuma plugina u IntelliJ IDEA
Da bi IntelliJ IDEA prepoznala vaš Marketplace, morate dodati link do vašeg updatePlugins.xml fajla.

Otvorite IntelliJ IDEA.

Idite na Settings/Preferences (Ctrl+Alt+S ili Cmd+,).

U levom meniju, idite na Plugins.

Kliknite na ikonicu zupčanika (⚙️) pored "Installed" i "Marketplace" tabova.

Izaberite Manage Plugin Repositories....

Kliknite na dugme + i dodajte RAW URL do vašeg updatePlugins.xml fajla na GitHubu.

Primer RAW URL-a (iz primera):
https://github.com/zarko-ned/zarko.github.io/raw/main/nastavnicki/updatePlugins.xml

Napomena: Ključno je da URL bude raw verzija fajla, a ne tree verzija koju vidite kada pregledate fajl na GitHubu.

Kliknite OK da sačuvate promene.

6. Dostupnost plugina i obaveštenja o ažuriranju
Nakon što ste dodali repozitorijum, vaš plugin će biti dostupan u IntelliJ IDEA Marketplace-u.

Kada uđete u Plugins sekciju i pretražujete po nazivu vašeg plugina (npr. "Nastavnički Plugin - RAF"), on bi trebalo da se pojavi.

Kada god napravite novu verziju plugina (ponavljajući korake 1-4 i ažurirajući updatePlugins.xml na GitHubu), korisnici koji su instalirali vaš plugin dobiće obaveštenje o dostupnom ažuriranju direktno u IntelliJ IDEA. Oni će moći da ažuriraju plugin jednim klikom.

Ovim koracima ste uspešno postavili sistem za distribuciju i ažuriranje vašeg IntelliJ IDEA plugina!