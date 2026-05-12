# 💳 Abonelik & Otomatik Ödeme Hatırlatma Uygulaması

Banka müşterilerinin düzenli abonelik ödemelerini (elektrik, su, internet, GSM vb.) tek bir platform üzerinden tanımlayabildiği, takip edebildiği ve ödeyebildiği bir bankacılık uygulamasıdır.

---

## 📌 Proje Özeti

| Özellik | Açıklama |
|---|---|
| **Amaç** | Düzenli abonelik ödemelerinin takibi, borç sorgulama ve ödeme |
| **Mimari** | REST API (Backend) + SPA (Frontend) |
| **Backend** | .NET 10 / C# – Web API |
| **Frontend** | React 19 (Vite) – JavaScript |
| **Veritabanı** | Microsoft SQL Server (LocalDB) |
| **ORM** | Entity Framework Core 10 |

---

## 🛠 Kullanılan Teknolojiler

### Backend
- **Framework:** ASP.NET Core 10 Web API
- **Dil:** C#
- **ORM:** Entity Framework Core 10.0.7
- **Veritabanı:** SQL Server (LocalDB)
- **API Dokümantasyonu:** Swashbuckle / Swagger UI
- **Serialization:** System.Text.Json (ReferenceHandler.IgnoreCycles)

### Frontend
- **Kütüphane:** React 19.2
- **Build Tool:** Vite 8
- **HTTP Client:** Axios
- **Routing:** React Router DOM 7
- **İkonlar:** Lucide React
- **Tasarım:** Vanilla CSS (Glassmorphism tema)

---

## 📊 Veri Modeli (Data Modeling)

### Tablolar

#### Customers (Müşteriler)
| Alan | Tip | Kısıtlama | Açıklama |
|---|---|---|---|
| Id | int | PK, Auto Increment | Birincil anahtar |
| FirstName | string(50) | Required | Müşteri adı |
| LastName | string(50) | Required | Müşteri soyadı |
| Email | string | Required, EmailAddress | E-posta adresi |

#### Subscriptions (Abonelikler)
| Alan | Tip | Kısıtlama | Açıklama |
|---|---|---|---|
| Id | int | PK, Auto Increment | Birincil anahtar |
| CustomerId | int | FK, Required | Müşteri referansı |
| Type | string(50) | Required | Abonelik türü (Elektrik, Su, İnternet, GSM) |
| ProviderName | string(100) | Required | Hizmet sağlayıcı adı |
| SubscriberNumber | string(50) | Required | Abonelik/Müşteri numarası |
| IsActive | bool | Default: true | Abonelik durumu (Aktif/Pasif) |

#### Payments (Ödemeler)
| Alan | Tip | Kısıtlama | Açıklama |
|---|---|---|---|
| Id | int | PK, Auto Increment | Birincil anahtar |
| SubscriptionId | int | FK, Required | Abonelik referansı |
| Amount | decimal(18,2) | Required | Ödeme tutarı |
| PaymentDate | DateTime | Required | Ödeme tarihi |
| Period | string(10) | Required | Ödeme dönemi (Örn: "2026 05") |
| Status | string(20) | Required | Ödeme durumu ("Basarili" / "Basarisiz") |

### İlişkiler (Relations)

```
Customer (1) ──────< Subscription (N)
                         │
Subscription (1) ──────< Payment (N)
```

- **Bir müşteri → birden fazla abonelik** sahibi olabilir (1:N)
- **Bir abonelik → birden fazla ödeme** kaydına sahip olabilir (1:N)
- İlişkiler `AppDbContext.OnModelCreating()` içinde Fluent API ile konfigüre edilmiştir.

### ER Diyagramı (Mermaid)

```mermaid
erDiagram
    CUSTOMER ||--o{ SUBSCRIPTION : "sahiptir"
    SUBSCRIPTION ||--o{ PAYMENT : "odemeleri vardir"

    CUSTOMER {
        int Id PK
        string FirstName
        string LastName
        string Email
    }

    SUBSCRIPTION {
        int Id PK
        int CustomerId FK
        string Type
        string ProviderName
        string SubscriberNumber
        bool IsActive
    }

    PAYMENT {
        int Id PK
        int SubscriptionId FK
        decimal Amount
        datetime PaymentDate
        string Period
        string Status
    }
```

---
![alt text](image.png)

## 🔌 API Endpoint Listesi

### Customers (Müşteri Yönetimi)
| Metot | Endpoint | Açıklama | CRUD |
|---|---|---|---|
| GET | `/api/Customers` | Tüm müşterileri listele | Read |
| GET | `/api/Customers/{id}` | Belirli müşteriyi getir (abonelikleriyle birlikte) | Read |
| POST | `/api/Customers` | Yeni müşteri oluştur | Create |
| DELETE | `/api/Customers/{id}` | Müşteri sil | Delete |

### Subscriptions (Abonelik Yönetimi)
| Metot | Endpoint | Açıklama | CRUD |
|---|---|---|---|
| GET | `/api/Subscriptions?customerId={id}` | Abonelikleri listele (opsiyonel müşteri filtresi) | Read |
| GET | `/api/Subscriptions/{id}` | Belirli aboneliği getir (ödemeleriyle birlikte) | Read |
| POST | `/api/Subscriptions` | Yeni abonelik oluştur | Create |
| PUT | `/api/Subscriptions/{id}` | Abonelik güncelle | Update |
| DELETE | `/api/Subscriptions/{id}` | Abonelik sil | Delete |
| GET | `/api/Subscriptions/{id}/debt` | **Borç sorgula (Mock dış servis)** | - |

### Payments (Ödeme İşlemleri)
| Metot | Endpoint | Açıklama | CRUD |
|---|---|---|---|
| GET | `/api/Payments?customerId={id}` | Ödemeleri listele (opsiyonel müşteri filtresi) | Read |
| GET | `/api/Payments/Subscription/{subId}` | Abonelik bazlı ödeme geçmişi | Read |
| POST | `/api/Payments` | **Ödeme yap (Mock ödeme servisi)** | Create |

### Reminders (Hatırlatmalar)
| Metot | Endpoint | Açıklama |
|---|---|---|
| GET | `/api/Reminders/Check?customerId={id}` | Ödenmemiş abonelikleri kontrol et |

---

## 🔄 Üçüncü Parti Servis Entegrasyonları (Mock)

Sistem, iki adet mock (sahte) üçüncü parti REST servisi ile etkileşim kurmaktadır:

### 1. Borç Sorgulama Servisi (`MockDebtService`)
- **Interface:** `IDebtService`
- **Implementasyon:** `MockDebtService`
- **İşlev:** Abonelik firmasından (belediye, elektrik idaresi vb.) güncel borç bilgisini sorgular.
- **Simülasyon:** 500ms gecikme + 100-1000 TL arası rastgele borç üretir.
- **Akıllı Kontrol:** Backend'de `SubscriptionsController`, dönem için zaten başarılı ödeme yapılmışsa dış servisten borç gelse bile kullanıcıya `Amount: 0` döner. Bu sayede mükerrer ödeme önlenir.
- **Dönen Veri:**
  - `Amount` – Borç tutarı
  - `DueDate` – Son ödeme tarihi
  - `Period` – Dönem bilgisi (Örn: "2026 05")
  - `SubscriberNumber` – Abone numarası

### 2. Ödeme Servisi (`MockPaymentService`)
- **Interface:** `IPaymentService`
- **Implementasyon:** `MockPaymentService`
- **İşlev:** Banka sanal POS simülasyonu; kredi kartı ile ödeme işlemini gerçekleştirir.
- **Simülasyon:** 1000ms gecikme + %90 başarılı, %10 başarısız sonuç.
- **Mükerrer Ödeme Koruması:** `PaymentsController.PostPayment` içinde aynı abonelik + dönem için daha önce başarılı ödeme yapılmışsa istek `400 BadRequest` ile reddedilir.

### Dependency Injection Kayıtları
```csharp
builder.Services.AddScoped<IDebtService, MockDebtService>();
builder.Services.AddScoped<IPaymentService, MockPaymentService>();
```
> Interface tabanlı tasarım sayesinde, ileride gerçek servislere geçiş yaparken sadece implementasyon sınıfları değiştirilir; controller'lar ve iş mantığı değişmez.

---

## 🔀 İş Akışı Diyagramı

### Borç Sorgulama → Ödeme Akışı

```mermaid
flowchart TD
    A["Uygulama Girişi"] --> B["Abonelikleri Listele"]
    B --> C{"Borç Sorgula?"}
    C -- Evet --> D["Mock Dış Servis Çağrısı - MockDebtService"]
    D --> E{"Dönem için ödeme yapılmış mı?"}
    E -- Evet --> F["Borç Tutarı = 0 olarak göster"]
    E -- Hayır --> G["Borç Bilgisini Göster"]
    G --> H{"Ödeme Yap?"}
    H -- Evet --> I["Mükerrer Ödeme Kontrolü"]
    I -- Zaten Ödenmiş --> J["400 BadRequest - Mükerrer ödeme engellendi"]
    I -- Ödenmemiş --> K["Ödeme Servisi - MockPaymentService"]
    K --> L{"Başarılı mı?"}
    L -- Evet --> M["Veritabanına Kaydet - Status: Basarili"]
    L -- Hayır --> N["Veritabanına Kaydet - Status: Basarisiz + Hata Göster"]
    C -- Hayır --> O["Kullanıcı başka işlem yapabilir"]
```

### Hatırlatma Mekanizması Akışı

```mermaid
flowchart TD
    A["GET /api/Reminders/Check?customerId=X"] --> B["Aktif abonelikleri getir"]
    B --> C["Her abonelik için döngü"]
    C --> D{"Bu dönem için başarılı ödeme var mı?"}
    D -- Evet --> E["Hatırlatma listesine EKLEME"]
    D -- Hayır --> F["Hatırlatma listesine ekle + mesaj oluştur"]
    E --> G["Sonraki abonelik"]
    F --> G
    G --> C
    G --> H["Hatırlatma listesini döndür"]
```

---

## 📁 Proje Yapısı

```
SubscriptionReminderApp/
├── SubscriptionReminder.sln                  # Solution dosyası
├── README.md                                  # Bu dosya
│
├── SubscriptionReminder.API/                  # Backend (.NET Web API)
│   ├── Controllers/
│   │   ├── CustomersController.cs             # Müşteri CRUD endpoint'leri
│   │   ├── SubscriptionsController.cs         # Abonelik CRUD + Borç sorgulama
│   │   ├── PaymentsController.cs              # Ödeme işlemleri + mükerrer kontrol
│   │   └── RemindersController.cs             # Hatırlatma kontrol endpoint'i
│   ├── Models/
│   │   ├── Customer.cs                        # Müşteri entity
│   │   ├── Subscription.cs                    # Abonelik entity
│   │   ├── Payment.cs                         # Ödeme entity
│   │   ├── PaymentRequest.cs                  # Ödeme isteği DTO
│   │   └── DebtInquiryResult.cs               # Borç sorgulama sonuç modeli
│   ├── Services/
│   │   ├── IDebtService.cs                    # Borç servisi interface
│   │   ├── IPaymentService.cs                 # Ödeme servisi interface
│   │   ├── MockDebtService.cs                 # Mock borç sorgulama implementasyonu
│   │   └── MockPaymentService.cs              # Mock ödeme implementasyonu
│   ├── Data/
│   │   └── AppDbContext.cs                    # EF Core DbContext (Fluent API)
│   ├── Middleware/
│   │   └── ErrorHandlingMiddleware.cs         # Global hata yakalama middleware
│   ├── Migrations/                            # EF Core migration dosyaları
│   ├── Program.cs                             # Uygulama giriş noktası, DI ve pipeline
│   └── appsettings.json                       # Bağlantı dizesi ve konfigürasyon
│
└── SubscriptionReminder.UI/                   # Frontend (React + Vite)
    ├── src/
    │   ├── api/
    │   │   └── api.js                         # Axios HTTP client + servis tanımları
    │   ├── pages/
    │   │   ├── Dashboard.jsx                  # Ana sayfa (özet, hatırlatmalar, son ödemeler)
    │   │   ├── Subscriptions.jsx              # Abonelik yönetimi (CRUD + borç + geçmiş)
    │   │   ├── Customers.jsx                  # Müşteri yönetimi (oluştur, listele, sil)
    │   │   └── AllPayments.jsx                # Tüm ödeme geçmişi listesi
    │   ├── App.jsx                            # Router + Sidebar + Layout
    │   ├── index.css                          # Global tasarım sistemi (Glassmorphism)
    │   └── main.jsx                           # React entry point
    └── package.json
```

---

## ✅ CRUD Yapısı Özet

| Resource | Create | Read | Update | Delete |
|---|:---:|:---:|:---:|:---:|
| **Customers** | ✅ POST | ✅ GET (list + detail) | ❌ | ✅ DELETE |
| **Subscriptions** | ✅ POST | ✅ GET (list + detail + filter) | ✅ PUT | ✅ DELETE |
| **Payments** | ✅ POST | ✅ GET (list + by subscription) | ❌ | ❌ |

> İsterlerle tam uyumlu: Customers → C/R/D, Subscriptions → C/R/U/D, Payments → C/R

---

## 🔐 İş Mantığı ve Kontroller

### Mükerrer Ödeme Kontrolü
Sistem, aynı abonelik ve dönem için mükerrer ödemeyi **iki katmanlı** olarak engeller:

1. **Borç sorgulama aşamasında** (`SubscriptionsController`): Dönem için başarılı ödeme varsa `Amount: 0` döner.
2. **Ödeme aşamasında** (`PaymentsController`): Aynı `SubscriptionId + Period` için başarılı ödeme varsa `400 BadRequest` döner.

### Hatırlatma Mantığı
- Aktif abonelikler sorgulanır
- Her abonelik için mevcut dönemde (`yyyy MM` formatında) başarılı ödeme olup olmadığı kontrol edilir
- Ödenmemişler hatırlatma listesine eklenir

### Başarısız Ödeme Kaydı
Başarısız ödemeler de `Status: "Basarisiz"` olarak veritabanına kaydedilir. Bu sayede kullanıcı tüm işlem geçmişini görebilir.

---

## 🖥 Frontend Sayfaları ve Özellikler

| Sayfa | Özellikler |
|---|---|
| **Dashboard** | Aktif abonelik sayısı, ödenmemiş borç sayısı, hatırlatma listesi, son 5 ödeme, müşteri seçimi, borç sorgula + öde |
| **Aboneliklerim** | Abonelik CRUD, borç sorgulama modalı, ödeme geçmişi modalı, aktif/pasif toggle |
| **Ödeme Geçmişi** | Tüm ödemelerin kronolojik listesi (başarılı/başarısız durum gösterimi) |
| **Müşteri Yönetimi** | Müşteri oluşturma, listeleme, silme |

---

## ⚙ Teknik Altyapı Detayları

### Error Handling
- `ErrorHandlingMiddleware` ile global exception handling uygulanmıştır.
- Development ortamında detaylı hata mesajı, production'da genel mesaj döner.

### CORS
- `AllowAll` politikası ile React uygulamasının API'ye erişimi sağlanmıştır.

### JSON Serialization
- `ReferenceHandler.IgnoreCycles` ile circular reference sorunları önlenmiştir.

### Logging
- Kritik işlemler (müşteri silme, ödeme işlemleri) `ILogger` ile loglanmaktadır.

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- .NET 10 SDK
- Node.js 18+
- SQL Server (LocalDB veya tam sürüm)

### Backend Kurulumu
```bash
cd SubscriptionReminder.API
dotnet ef database update        # Veritabanını oluştur
dotnet run                       # API'yi başlat (http://localhost:5007)
```

### Frontend Kurulumu
```bash
cd SubscriptionReminder.UI
npm install                      # Bağımlılıkları yükle
npm run dev                      # Dev server'ı başlat
```

### Test
- Swagger UI: `http://localhost:5007/swagger`
- Frontend: `http://localhost:5173`

---

## 🤖 Yapay Zeka Kullanımı

Bu projede yapay zeka destekli geliştirme yaklaşımı bilinçli olarak kullanılmıştır. Aşağıda AI'ın hangi alanlarda, nasıl kullanıldığı ve her bir çıktının nasıl gözden geçirildiği detaylandırılmıştır.

### AI Kullanım Alanları

| Alan | Kullanım Şekli | Gözden Geçirme |
|---|---|---|
| **Kod Üretimi** | Controller, Model ve Service sınıflarının iskelet yapılarının oluşturulması | Her üretilen kod satır satır incelenip proje mimarisine uygun şekilde düzenlendi |
| **Refactoring** | Dashboard ve Subscriptions sayfalarında tekrar eden kodların birleştirilmesi | AI önerileri değerlendirilip sadece mantıklı bulunanlar uygulandı |
| **Validation Kuralları** | Data Annotation'ların (`[Required]`, `[MaxLength]`, `[EmailAddress]`) model sınıflarına eklenmesi | Validation kuralları iş gereksinimlerine göre ayarlandı |
| **API Tasarım Önerileri** | RESTful endpoint yapılandırması ve HTTP metot seçimleri | REST best practice'lere uygunluk kontrol edildi |
| **Business Rule Açıklamaları** | Mükerrer ödeme kontrolü ve hatırlatma mantığı için yorum satırları | Türkçe açıklamalar projeye özel olarak düzenlendi |
| **Dokümantasyon** | README.md, ER Diyagramı ve akış diyagramlarının oluşturulması | Proje gerçeğiyle karşılaştırılıp tutarsızlıklar düzeltildi |
| **CSS Tasarım** | Glassmorphism temeli CSS değişkenlerinin oluşturulması | Renk paleti ve spacing değerleri manuel olarak fine-tune edildi |
| **Hata Çözümü** | CORS hataları, EF Core circular reference ve migration sorunlarının çözümü | Root cause analizi yapılarak çözüm uygulandı |

### AI Kullanım Yaklaşımı

> **Önemli:** AI çıktıları hiçbir zaman doğrudan kullanılmamıştır. Her üretilen kod parçası:
> 1. Projenin mevcut mimarisine uygunluğu kontrol edilmiştir
> 2. İş gereksinimleriyle örtüşüp örtüşmediği doğrulanmıştır
> 3. Gereksiz veya hatalı kısımlar temizlenmiştir
> 4. Türkçe yorum satırları eklenerek kodun okunabilirliği artırılmıştır

### AI'dan Alınmayan (Manuel Geliştirilen) Kısımlar
- Veritabanı şema tasarımı ve tablo ilişkileri
- İş akışı kararları (ör: mükerrer ödeme kontrolünün iki katmanlı yapılması)
- Uygulama mimarisi tercihleri (ör: Interface tabanlı servis tasarımı)
- Test senaryoları ve edge case yönetimi

---

## 📄 Lisans

Bu proje case study çalışması olarak geliştirilmiştir.
