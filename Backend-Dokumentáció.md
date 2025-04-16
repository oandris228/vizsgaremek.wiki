# Backend dokumentáció
## Letöltés és futtatás
1. töltse le zip formátumban, vagy klónozza a repo web branch-ét
2. a kicsomagolt mappát nyissa meg egy kódszerkesztő programban és a .env example fájl-t .env-re nevezze át, majd az adja meg az adatbázis hivatkozását
3. nyissa meg a kicsomagolt mappát egy terminálban és írja be a következő parancsokat:
   - `cd backend`
   - `npm i` (ha más csomagkezelőt használ akkor kérem használja annak a megfelelőjét)
   - `npx prisma db push`
   - `npm run start` vagy `npm run start:debug`

## Dokumentáció
A Swagger dokumentáció megnyitásához a `localhost:3000/apidoc` oldalra menjen fel