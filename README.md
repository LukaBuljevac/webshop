# 🛒 Webshop

Projekt izrađen u sklopu kolegija iz web programiranja --- fullstack
webshop aplikacija s **Reactom (frontend)**, **Node.js/Express
(backend)** i **MySQL** bazom podataka.

Repozitorij: https://github.com/LukaBuljevac/webshop

## 📋 O projektu

Ovo je webshop aplikacija izrađena u edukativne svrhe.

## ✅ Funkcionalnosti

✔ Registracija i prijava korisnika\
✔ Pregled proizvoda\
✔ Dodavanje proizvoda u košaricu\
✔ REST API na backendu\
✔ Spremanje podataka u MySQL bazu

## 🧰 Tehnologije

-   Frontend: React (Vite)\
-   Backend: Node.js, Express\
-   Baza podataka: MySQL\
-   Lokalni razvoj baze: phpMyAdmin (XAMPP)

▶️ Pokretanje aplikacije (Backend + Frontend)
1) Pokretanje backenda (Node.js / Express)

U rootu projekta otvoriti terminal i odi u backend mapu:

cd backend
npm install
npm run dev

Backend će se pokrenuti na:
http://localhost:4000


2) Pokretanje frontenda (React)

U drugom terminalu (ili nakon backenda), odi u frontend mapu:

cd frontend
npm install
npm run dev


React aplikacija će se pokrenuti na:
http://localhost:5137

Napomena:

Backend i frontend se pokreću odvojeno (u dva terminala).

Provjerite .env u backendu da su podaci za bazu točni.

Ako frontend zove backend, a portovi su različiti, možda treba biti postavljen proxy u frontend/package.json (npr. "proxy": "http://localhost:5000").

## 🗄 Baza podataka (MySQL -- XAMPP/phpMyAdmin)

Projekt koristi MySQL bazu podataka, a za lokalni razvoj se koristi
phpMyAdmin kroz XAMPP.

1.  Instalirati XAMPP\
2.  Pokrenuti Apache i MySQL\
3.  Otvoriti http://localhost/phpmyadmin\
4.  Kreirati bazu webshop

## 📄 Licenca

Projekt je izrađen u edukativne svrhe.
