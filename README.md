# 🔧 Teknik Servis Otomasyonu – Masaüstü

Teknik servislerin arıza, müşteri, personel, ürün, satış ve fatura kayıtlarını tek yerden yönettiği WinForms uygulaması. [Web uygulamasıyla](https://github.com/firatysrgl/TeknikServisOtomasyonu-Web) aynı MSSQL veritabanını kullanır.

> Bu proje, Murat Yücedağ'ın Udemy'deki "C# ile DevExpress'de Teknik Servis ve Ürün Takip Sistemi" eğitimi üzerine geliştirildi. Web tarafındaki ses analizi modülünü kursun üzerine ben ekledim.

## Özellikler

- **Servis:** arızalı ürün kaydı, arıza listesi ve detayı
- **Müşteri ve personel:** müşteri, personel ve departman kayıtları
- **Ürün ve satış:** ürün, kategori, satış ve fatura işlemleri
- **Raporlama:** ürün, marka ve il bazında istatistikler
- **Diğer:** kullanıcı girişi, QR kod üretimi, döviz kuru ekranı, notlar ve e-posta gönderimi

## Teknolojiler

C#, WinForms, .NET Framework 4.7.2, Entity Framework 6, MSSQL (17 tablo), DevExpress 25.1, MessagingToolkit.QRCode

## Kurulum

1. Repoyu klonla: `git clone https://github.com/firatysrgl/TeknikServisOtomasyonu.git`
2. MSSQL'de yeni bir veritabanı oluştur ve `VeritabaniScript.sql` dosyasını çalıştır.
3. `App.config` içindeki bağlantı bilgisini kendi SQL Server'ına göre düzenle.
4. Projeyi Visual Studio ile aç ve F5 ile çalıştır. DevExpress 25.1 kurulu olmalı.

Giriş yapabilmek için `TBL_Admin` tablosuna bir kullanıcı adı ve şifre ekle.

## Ekran görüntüleri

![Giriş](screenshots/login.png)
![Ana sayfa](screenshots/anasayfa.png)
![Ürün yönetimi](screenshots/ürün-listesi.png)
![İstatistikler](screenshots/istatistikler.png)

## Geliştirici

Fırat Yunus Yaşaroğlu · [LinkedIn](https://www.linkedin.com/in/firat-yunus-yasaroglu/) · [GitHub](https://github.com/firatysrgl) · [contact@firatyunus.com](mailto:contact@firatyunus.com)
