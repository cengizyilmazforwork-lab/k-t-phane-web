# Orhangazi Kütüphanesi Otomasyonu

Bu proje, **ASP.NET Core MVC** mimarisi ve **Entity Framework Core (Code-First)** yaklaşımı kullanılarak geliştirilmiş kapalı devre bir kütüphane yönetim ve katalog otomasyonudur. Sistem; kitap demirbaş/barkod takibi, üye yönetimi, ödünç/iade süreçleri ve kara liste kontrolünü tek bir yönetici paneli üzerinden toplarken, ziyaretçilere salt okunur bir kitap kataloğu sunar.

## Öne Çıkan Özellikler

* **Kitap ve Demirbaş Yönetimi:** Manuel ID / barkod tanımlama, A–Z hızlı ön-ek seçimi, çoklu adet ekleme, barkod güncelleme, tekli ve toplu silme işlemleri.
* **Ödünç ve İade Takibi:** Kitapları üyelere atama, alış ve 15 günlük teslim tarihini otomatik hesaplama, teslim alma ve raftaki/ödünçteki adetleri anlık görüntüleme.
* **Üye ve Kara Liste Yönetimi:** Üye ekleme/güncelleme/silme ve üye yasaklama işlemleri; yasaklanan üyenin üzerindeki kitapların otomatik olarak rafa iade edilmesiyle veri bütünlüğünün korunması.
* **Kategori Yönetimi ve Katalog:** Dinamik kitap türleri oluşturma/silme ve ziyaretçilere açık kategori filtrelemeli kitap vitrini.
* **Güvenlik:** Çerez tabanlı kimlik doğrulama (`Cookie Authentication`) ve `[Authorize]` filtresi ile korunan yönetici paneli.

## Kullanılan Teknolojiler ve Mimari

* **Framework & Mimari:** ASP.NET Core MVC (.NET), Razor Views, Bootstrap
* **Veritabanı & ORM:** Entity Framework Core (Code-First, Fluent API, Data Seeding), SQLite
* **Sorgulama & Desenler:** LINQ, Lambda Expressions, Dependency Injection, Defensive Programming

## Proje Yapısı

* `Controllers/` — `AdminController`, `AccountController` ve `KitapController` ile iş mantığı ve yönlendirmeler
* `Models/` — `Kitap`, `Kullanici`, `Tur` ve `YasakliEposta` veri modelleri
* `Data/` — `KutuphaneDbContext` veritabanı bağlamı ve yapılandırmaları
* `Views/` — Razor (`.cshtml`) arayüzleri ve ortak `_Layout.cshtml` şablonu
* `Program.cs` — Servis kayıtları, güvenlik ayarları ve başlangıç verilerinin (seed) yüklenmesi

## Kurulum ve Çalıştırma

1. Depoyu bilgisayarına klonla veya indir.
2. Projeyi **Visual Studio** veya **Visual Studio Code** ile aç.
3. Gerekli NuGet paketlerinin yüklendiğinden emin ol (`dotnet restore`).
4. Uygulamayı çalıştır (`dotnet run` veya Visual Studio üzerinden başlat). İlk açılışta SQLite veritabanı dosyası ve başlangıç verileri otomatik olarak oluşturulur.
