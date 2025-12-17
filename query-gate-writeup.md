# Query Gate – Linux & MySQL Write-up

## Amaç
Bu çalışmada Linux üzerinden bir MySQL servisine erişim sağlanmış, veritabanı keşfi yapılmış ve yanlış yapılandırma (misconfiguration) tespit edilmiştir. Amaç, temel bilgi toplama ve veritabanı analiz adımlarını uygulamalı olarak gerçekleştirmektir.

---

## Veritabanı Nedir?
Veritabanı, verileri düzenli, güvenli ve etkin bir şekilde saklamak ve yönetmek için kullanılan sistemlerdir.  
Veriler genellikle tablolar, satırlar ve sütunlar halinde tutulur.

### Veritabanı İşlevleri
- Veri depolama
- Veri sorgulama
- Veri güncelleme
- Güvenlik ve erişim kontrolü

---

## SQL (Structured Query Language)
SQL, veritabanları üzerinde veri ekleme, silme, güncelleme ve sorgulama işlemleri için kullanılan standart bir dildir.

---

## Veritabanı Türleri
- **İlişkisel Veritabanları (SQL):** MySQL, PostgreSQL
- **Document Based Veritabanları (NoSQL):** MongoDB, CouchDB
- **Key-Value Veritabanları:** Redis, DynamoDB

---

## Kullanılan Ortam
- İşletim Sistemi: Linux
- Veritabanı Servisi: MySQL
- Araçlar: nmap, mysql client

---

## Bilgi Toplama (Reconnaissance)

Hedef sistemde açık portları ve çalışan servisleri tespit etmek için port taraması yapılmıştır.

```bash
nmap -sS <target-ip>
pwd
ls -la
cd /var/log
mysql -u root -h <target-ip>

```
```sql
SHOW DATABASES;
USE detective_inspector;
SHOW TABLES;
SELECT * FROM hacker_list;
SELECT name, surname, age FROM users;
INSERT INTO users (name, surname, age) VALUES ('Lynn', 'Spence', 37);
UPDATE users SET age = 34 WHERE name = 'Lynn';
DELETE FROM users WHERE age > 60;
DESCRIBE hacker_list;
DROP TABLE <table-name>;
DROP DATABASE <database-name>;
``` 
