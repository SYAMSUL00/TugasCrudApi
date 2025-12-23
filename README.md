# Node.js CRUD REST API

REST API sederhana menggunakan **Node.js**, **Express.js**, dan **MySQL**  
dengan fitur CRUD untuk **Users, Categories, dan Products**.

---

## Cara Menjalankan
```bash
npm install
npm start

http://localhost:3000

Konfigurasi Database

Buat file .env:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=nama_database
PORT=3000

Endpoint API:

Users

GET /users

GET /users/:id

POST /users

PUT /users/:id

DELETE /users/:id

Categories:

GET /categories

GET /categories/:id

POST /categories

PUT /categories/:id

DELETE /categories/:id

Products:

GET /products

GET /products/:id

POST /products

PUT /products/:id

DELETE /products/:id


Testing:

API diuji menggunakan Postman dengan format request & response JSON.


Teknologi:

Node.js

Express.js

MySQL

dotenv

Postman


Syamsul Hidayatulloh (24090117)
Praktikum Pemrograman Web – Semester 3
Teknik Informatika