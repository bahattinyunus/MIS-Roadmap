# SQL Database Design - E-Ticaret Sistemi

## 📋 Proje Özeti

Küçük ölçekli bir e-ticaret platformu için ilişkisel veritabanı tasarımı. Bu proje, veri modelleme, normalizasyon ve SQL sorgulama becerilerini geliştirmeyi amaçlar.

## 🎯 Öğrenme Hedefleri

- İlişkisel veritabanı tasarımı (ERD)
- Normalizasyon (1NF, 2NF, 3NF)
- SQL DDL ve DML komutları
- JOIN işlemleri ve alt sorgular
- İndeksleme ve performans optimizasyonu

## 🗂️ Veritabanı Şeması

### Tablolar

#### 1. Customers (Müşteriler)
- customer_id (PK)
- first_name
- last_name
- email
- phone
- created_at

#### 2. Products (Ürünler)
- product_id (PK)
- product_name
- description
- price
- stock_quantity
- category_id (FK)

#### 3. Categories (Kategoriler)
- category_id (PK)
- category_name
- parent_category_id (FK, self-referencing)

#### 4. Orders (Siparişler)
- order_id (PK)
- customer_id (FK)
- order_date
- total_amount
- status

#### 5. Order_Items (Sipariş Kalemleri)
- order_item_id (PK)
- order_id (FK)
- product_id (FK)
- quantity
- unit_price

## 📊 ERD (Entity Relationship Diagram)

```
[Customers] 1---N [Orders] 1---N [Order_Items] N---1 [Products]
                                                         |
                                                         N
                                                         |
                                                         1
                                                   [Categories]
```

## 🚀 Kurulum

### Gereksinimler
- PostgreSQL 14+
- pgAdmin veya DBeaver (opsiyonel)

### Adımlar
1. PostgreSQL'i yükle
2. Yeni bir veritabanı oluştur: `CREATE DATABASE ecommerce_db;`
3. `schema.sql` dosyasını çalıştır
4. `queries.sql` ile örnek sorguları test et

## 📝 Örnek Sorgular

### 1. En çok satan 5 ürünü listele
```sql
-- queries.sql dosyasında
```

### 2. Müşteri bazında toplam harcama
```sql
-- queries.sql dosyasında
```

### 3. Kategori bazında stok durumu
```sql
-- queries.sql dosyasında
```

## 🎓 Post-AI Perspektifi

**AI Kullanımı:**
- ChatGPT ile ERD tasarımı brainstorming
- SQL sorgu optimizasyonu için AI asistanı
- Veri modeli için best practice önerileri

**Manuel Beceri:**
- Normalizasyon kararları
- İş kurallarının veritabanına yansıtılması
- Performans trade-off'ları

## 📚 Kaynaklar

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Database Design Tutorial](https://www.lucidchart.com/pages/database-diagram/database-design)
- Kitap: "Database Design for Mere Mortals" - Michael J. Hernandez

## ✅ İlerleme

- [ ] ERD tasarımı tamamlandı
- [ ] Schema oluşturuldu
- [ ] Örnek veriler eklendi
- [ ] Temel sorgular yazıldı
- [ ] Performans optimizasyonu yapıldı

## 🔄 Gelecek Geliştirmeler

- Stored procedure'ler ekle
- Trigger'lar ile iş kuralları
- View'lar ile raporlama
- Python ile veri manipülasyonu
