# Kezdés
## Az asztali alkalmazás elindításához a következő lépések szükségesek:
### XAMPP elindítása
ha nincs, telepítse le a XAMPP alkalmazást és indítsa el az Apache és a MySQL modulokat (ha másfajta adatbázis kezelő rendszert szeretne alkalmazni megvan rá a lehetőség, viszont ez a dokumentáció nem tér ki ezekre az esetekre és azt magától kell megoldania)
### Adatbázis létrehozása és futtatása
A Backend automatikusan legenerálja az adatbázist, viszont ha teszt adatokat is szeretne használni, a backend futtatása előtt importálja be a dump sql fájl-t az adatbázis kezelőjébe.
### Backend letöltése és futtatása
* töltse le zip formátumban, vagy klónozza a repo web branch-ét
* a kicsomagolt mappát nyissa meg egy kódszerkesztő programban és a .env example fájl-t .env-re nevezze át, majd az adja meg az adatbázis hivatkozását
* nyissa meg a kicsomagolt mappát egy terminálban és írja be a következő parancsokat:
1. `cd backend`
1. `npm i` (ha más csomagkezelőt használ akkor kérem használja annak a megfelelőjét)
1. `npx prisma db push`
1. `npm run start` vagy `npm run start:debug`

### Asztali alkalmazás letöltése és futtatása
* töltse le zip formátumban, vagy klónozza a repo java-asztali branch-ét
* a kicsomagolt mappát nyissa meg egy kódszerkesztő programban
* menjen rá a file menü pontra ott válassza ki a project structure opciot majd menjen bele a librariesra és importálja mavenböl a következőket
> `org.openjfx:javafx-base:17.0.6`  
> `org.openjfx:javafx-base:win:17.0.6`  
> `org.openjfx:javafx-controls:17.0.6`  
> `org.openjfx:javafx-controls:win:17.0.6`  
> `org.openjfx:javafx-fxml:17.0.6`  
> `org.openjfx:javafx-graphics:17.0.6`  
> `com.konghq:unirest-java:3.14.5`
* végül futtassa le a HelloApplication.javat 