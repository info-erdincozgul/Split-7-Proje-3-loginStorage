# React E-Ticaret Uygulaması
## Proje Hakkında
Bu proje, temel bir e-ticaret uygulamasının ürün ve kategori listeleme sayfalarını içerir. Uygulama, kullanıcıların oturum açma (login) işlemini gerçekleştirmesine olanak tanır ve başarılı bir girişin ardından ürünlerin ve kategorilerin listelendiği ana sayfaya yönlendirir. En dikkat çeken özellik, kullanıcı email bilgisinin localStorage'da saklanarak bir sonraki ziyaretlerde formun otomatik olarak doldurulmasıdır.

Bu proje, React Router ile sayfa yönlendirme, Bootstrap ve Reactstrap ile UI bileşenleri kullanma, axios ile API çağrıları yapma ve react-toastify ile kullanıcıya bildirimler gösterme gibi modern React geliştirme pratiklerini bir araya getirir.
## Başlıca Özellikler:
* Kullanıcı Girişi:
    * Login.jsx bileşeni, bir kullanıcı giriş formu sunar.
    * Giriş başarılı olduğunda, kullanıcıya özel bir karşılama mesajı gösterilir ve ürün listeleme sayfasına yönlendirilir.
    * Hatalı giriş durumunda, kullanıcıya bir hata mesajı gösterilir ve hata sayfasına yönlendirilir.
* localStorage Kullanımı:
    * Kullanıcının giriş yaptığı email bilgisi localStorage'da saklanır.
    * Bu sayede, kullanıcı sayfayı her yenilediğinde veya uygulamayı tekrar ziyaret ettiğinde, email alanı otomatik olarak önceden doldurulur.
* API Entegrasyonu:
    * axios kütüphanesi kullanılarak harici bir mock API'den kullanıcı verileri çekilir.
    * Bu veriler, girilen email ve parola ile eşleştirilerek kullanıcının kimliği doğrulanır.
* Durum ve Form Yönetimi:
    * useState hook'u ile form verileri ve bileşen durumu yönetilir.
    * Kullanıcı girişi için formdaki input alanları, form verilerine bağlı olarak güncellenir.
* Toast Bildirimleri: react-toastify kütüphanesi ile giriş işleminin sonucuna (başarılı veya hatalı) bağlı olarak kullanıcıya anlık bildirimler gösterilir.
* Bileşen Tabanlı Yapı: Proje, farklı sorumlulukları olan modüler bileşenlere ayrılmıştır (Header, Footer, Login, Products, CategoryList gibi).
## Proje Yapısı
* src/ Klasörü:
    * App.jsx: Uygulamanın ana yönlendirme mantığını (react-router-dom ile) ve ana bileşenlerini (Header, Footer, ToastContainer) içerir.
    * components-1/:
        * Header.jsx: Uygulama başlığını ve ana sayfaya dönüş butonu içerir.
        * Footer.jsx: Telif hakkı bilgisi içerir.
        * Login.jsx: Kullanıcı giriş formunu, localStorage entegrasyonunu ve API çağrısını yönetir.
        * Products.jsx: Ürünlerin listelendiği ana sayfayı temsil eder.
        * SideBar.jsx: Kategorilerin listelendiği yan menü.
        * CategoryList.jsx: Kategori listesini oluşturan bileşen.
        * Category.jsx: Tek bir kategori öğesini temsil eder.
        * Product.jsx: Tek bir ürün kartını temsil eder.
        * ErrorPage.jsx: Hatalı giriş durumunda gösterilen sayfa.
## Nasıl Çalıştırılır?
Bu projeyi yerel ortamınızda çalıştırmak için Node.js ve npm'in kurulu olması gerekir.
1. Gerekli Paketleri Yükleyin:
```
Bash
npm install
```
2. Uygulamayı Başlatın:
```
Bash
npm run dev
```
3. Tarayıcıda Görüntüleyin: Komut çalıştıktan sonra, projeniz genellikle http://localhost:5173/ (veya benzer bir port) adresinde otomatik olarak açılır. Açılmazsa, bu adresi tarayıcınızın adres çubuğuna elle yazarak görüntüleyebilirsiniz.
## Kazanımlar
Bu projeyi inceleyerek veya üzerinde çalışarak aşağıdaki konularda deneyim kazanabilirsiniz:
* React Router: Çok sayfalı bir uygulamada sayfa yönlendirmesini nasıl yöneteceğinizi öğrenirsiniz.
* localStorage: Kullanıcı verilerini tarayıcıda yerel olarak saklama ve okuma pratiklerini öğrenirsiniz.
* API Entegrasyonu: axios ile asenkron veri çekme işlemlerini ve bu verileri UI'da gösterme tekniklerini anlarsınız.
* Form Yönetimi: useState ile kontrollü form bileşenleri oluşturmayı öğrenirsiniz.
* Reactstrap ve Bootstrap: Hazır UI bileşenlerini kullanarak hızlı bir şekilde modern arayüzler tasarlamayı tecrübe edersiniz.
* Toast Bildirimleri: Kullanıcıya geri bildirim sağlamak için bildirim kütüphanelerini nasıl kullanacağınızı görürsünüz.