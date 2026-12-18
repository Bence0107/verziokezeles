# Verziókezelés (git)

## Első push
- Helyi repo létrehozása
    > git init
- Ellenőrzés
    > git status
- Előkészítjük a fájlokat
    > git add .
- Ellenőrzés
    > git status
- Felhasználónév beállítása
    > git config user.name "..."
- Email-cím beállítása
    > git config user.email "..."
- Új verzió megszületése
    > git commit -m "first commit"
- Távoli repo létrehozása (Github)
    > Profil -> Repositories -> New
- A helyi repo és a github repo összekapcsolása
    > git remote add origin https://token@github.com/...
- Pusholás
    > git push -u origin master / main

## További push
- Ellenőrzés
    > git status
- Előkészítjük azokat a fájlokat, amikben történt módosítás
    > git add .
- Ellenőrzés
    > git status
- Új verzió megszületése
    > git commit -m "second commit"
- Pusholás
    > git push