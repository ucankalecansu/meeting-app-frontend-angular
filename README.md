# Toplantı Uygulaması (MeetingApp) Frontend

Bu proje [Angular CLI](https://github.com/angular/angular-cli) sürüm 20.2.0 ile oluşturulmuştur.

## Proje Hakkında

Toplantı Uygulaması, kullanıcıların hesap oluşturabildiği, giriş yapabildiği ve toplantıları görüntüleyebildiği bir web uygulamasıdır. Uygulama şu özelliklere sahiptir:

- Kullanıcı kaydı ve girişi
- Toplantı listesini görüntüleme
- E-posta gönderme fonksiyonu
- Bootstrap 5.3.7 ile modern kullanıcı arayüzü

## Geliştirme Sunucusu

Yerel geliştirme sunucusunu başlatmak için aşağıdaki komutu çalıştırın:

```bash
ng serve
```

Sunucu başladıktan sonra, tarayıcınızı açın ve `http://localhost:4200/` adresine gidin. Kaynak dosyalarında herhangi bir değişiklik yaptığınızda uygulama otomatik olarak yeniden yüklenecektir.

## Proje Yapısı

Uygulama şu temel modüllerden oluşmaktadır:

- **Auth**: Kimlik doğrulama işlemlerini (giriş, kayıt) içerir
- **Meetings**: Toplantı listesi ve toplantı yönetimi işlevlerini içerir
- **User**: Kullanıcı profili ve ayarları
- **Shared**: Tüm uygulama genelinde paylaşılan bileşenler

## Kod İskelesi Oluşturma

Angular CLI, güçlü kod iskelesi oluşturma araçları içerir. Yeni bir bileşen oluşturmak için aşağıdaki komutu çalıştırın:

```bash
ng generate component bileşen-adı
```

Kullanılabilir şematiklerin (bileşenler, direktifler veya borular gibi) tam listesi için aşağıdaki komutu çalıştırın:

```bash
ng generate --help
```

## Derleme

Projeyi derlemek için aşağıdaki komutu çalıştırın:

```bash
ng build
```

Bu, projenizi derleyecek ve derleme çıktılarını `dist/` dizininde saklayacaktır. Varsayılan olarak, üretim derlemesi uygulamanızı performans ve hız için optimize eder.

## Unit Testlerin Çalıştırılması

[Karma](https://karma-runner.github.io) test çalıştırıcısı ile birim testleri yürütmek için aşağıdaki komutu kullanın:

```bash
ng test
```

## Uçtan Uca (E2E) Testlerin Çalıştırılması

Uçtan uca (e2e) testler için aşağıdaki komutu çalıştırın:

```bash
ng e2e
```

Angular CLI, varsayılan olarak uçtan uca test çerçevesi ile birlikte gelmez. İhtiyaçlarınıza uygun bir test çerçevesi seçebilirsiniz.

## Bağımlılıklar

Uygulama aşağıdaki temel bağımlılıkları kullanmaktadır:

- Angular 20.2.0
- Bootstrap 5.3.7
- RxJS 7.8.0

## Ek Kaynaklar

Angular CLI kullanımı hakkında daha fazla bilgi için, ayrıntılı komut referansları dahil olmak üzere [Angular CLI Genel Bakış ve Komut Referansı](https://angular.dev/tools/cli) sayfasını ziyaret edin.
