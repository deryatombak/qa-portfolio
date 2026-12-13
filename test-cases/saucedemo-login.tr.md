# Saucedemo Giriş Sayfası - Test Senaryoları

**Test Edilen Uygulama:** https://www.saucedemo.com
**Modül:** Giriş (Login)
**Test Eden:** Derya
**Tarih:** 2026-12-13

## Test Senaryoları

| ID | Başlık | Ön Koşullar | Adımlar | Test Verisi | Beklenen Sonuç | Durum |
|----|--------|-------------|---------|--------------|-----------------|-------|
| TC-LOGIN-01 | Geçerli bilgilerle başarılı giriş | Kullanıcı login sayfasında | 1. Kullanıcı adını gir<br>2. Şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `standard_user`<br>Şifre: `secret_sauce` | Kullanıcı `inventory.html` sayfasına yönlendirilir, Products sayfası görüntülenir | Pass |
| TC-LOGIN-02 | Geçersiz/var olmayan kullanıcı adıyla giriş | Kullanıcı login sayfasında | 1. Geçersiz kullanıcı adı gir<br>2. Herhangi bir şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `standart_user` (yazım hatası)<br>Şifre: `secret_sauce` | Hata mesajı: "Epic sadface: Username and password do not match any user in this service" | Pass |
| TC-LOGIN-03 | Boş kullanıcı adı ve şifre ile giriş | Kullanıcı login sayfasında | 1. Her iki alanı da boş bırak<br>2. Login'e tıkla | Kullanıcı adı: boş<br>Şifre: boş | Hata mesajı: "Epic sadface: Username is required" | Pass |
| TC-LOGIN-04 | Kilitli kullanıcı ile giriş | Kullanıcı login sayfasında | 1. Kilitli kullanıcı adını gir<br>2. Geçerli şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `locked_out_user`<br>Şifre: `secret_sauce` | Hata mesajı: "Epic sadface: Sorry, this user has been locked out." | Pass |
| TC-LOGIN-05 | Doğru kullanıcı adı, yanlış şifre ile giriş | Kullanıcı login sayfasında | 1. Geçerli kullanıcı adını gir<br>2. Yanlış şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `standard_user`<br>Şifre: `wrong123` | Hata mesajı: "Epic sadface: Username and password do not match any user in this service" | Pass |
| TC-LOGIN-06 | Doğru kullanıcı adı, boş şifre ile giriş | Kullanıcı login sayfasında | 1. Geçerli kullanıcı adını gir<br>2. Şifreyi boş bırak<br>3. Login'e tıkla | Kullanıcı adı: `standard_user`<br>Şifre: boş | Hata mesajı: "Epic sadface: Password is required" | Pass |
| TC-LOGIN-07 | Farklı harf büyüklüğünde kullanıcı adıyla giriş | Kullanıcı login sayfasında | 1. Farklı harf büyüklüğünde kullanıcı adı gir<br>2. Geçerli şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `Standard_User`<br>Şifre: `secret_sauce` | Giriş reddedilir (kullanıcı adı alanı büyük/küçük harfe duyarlı); standart hata mesajı görüntülenir | Pass |
| TC-LOGIN-08 | Login butonu yerine Enter tuşuyla giriş | Kullanıcı login sayfasında | 1. Geçerli kullanıcı adı ve şifreyi gir<br>2. Enter tuşuna bas | Kullanıcı adı: `standard_user`<br>Şifre: `secret_sauce` | Kullanıcı, Login butonuna tıklamakla aynı şekilde başarıyla giriş yapar | Pass |
| TC-LOGIN-09 | Başında/sonunda boşluk olan kullanıcı adıyla giriş | Kullanıcı login sayfasında | 1. Başında/sonunda boşluk olan kullanıcı adı gir<br>2. Geçerli şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `" standard_user "`<br>Şifre: `secret_sauce` | Giriş reddedilir; kullanıcı adındaki boşluklar kırpılmaz (trim edilmez); standart hata mesajı görüntülenir | Pass |
| TC-LOGIN-10 | Kullanıcı adı alanında SQL injection denemesi | Kullanıcı login sayfasında | 1. Kullanıcı adı alanına SQL injection payload'ı gir<br>2. Herhangi bir şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `' OR '1'='1`<br>Şifre: `secret_sauce` | Giriş reddedilir; bypass oluşmaz; standart hata mesajı görüntülenir | Pass |
| TC-LOGIN-11 | Kullanıcı adı alanında XSS denemesi | Kullanıcı login sayfasında | 1. Kullanıcı adı alanına script etiketi gir<br>2. Herhangi bir şifre gir<br>3. Login'e tıkla | Kullanıcı adı: `<script>alert(1)</script>`<br>Şifre: `secret_sauce` | Script çalıştırılmaz; girdi düz metin olarak işlenir; giriş reddedilir | Pass |
| TC-LOGIN-12 | Çok uzun kullanıcı adı stringi ile giriş | Kullanıcı login sayfasında | 1. Kullanıcı adı alanına çok uzun bir string gir<br>2. Herhangi bir şifre gir<br>3. Login'e tıkla | Kullanıcı adı: uzun birleştirilmiş string (200+ karakter)<br>Şifre: `secret_sauce` | Uygulama çökmez; giriş standart hata mesajıyla reddedilir | Pass |
| TC-LOGIN-13 | Kullanıcı adı/şifre alanlarının yer değiştirmesi | Kullanıcı login sayfasında | 1. Kullanıcı adı alanına geçerli bir credential değeri gir<br>2. Şifre alanına başka bir geçerli credential değeri gir<br>3. Login'e tıkla | Kullanıcı adı: `secret_sauce`<br>Şifre: `secret_sauce` / `problem_user` | Giriş reddedilir; standart hata mesajı görüntülenir | Pass |
| TC-LOGIN-14 | `problem_user` ile giriş | Kullanıcı login sayfasında | 1. Kullanıcı adını gir<br>2. Geçerli şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `problem_user`<br>Şifre: `secret_sauce` | Giriş başarılı olur ve Products sayfasına yönlendirilir, ancak ürün görselleri bozuk/aynı görünür (bilinen görsel hata) | Pass (hata gözlemlendi) |
| TC-LOGIN-15 | `performance_glitch_user` ile giriş | Kullanıcı login sayfasında | 1. Kullanıcı adını gir<br>2. Geçerli şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `performance_glitch_user`<br>Şifre: `secret_sauce` | Giriş başarılı olur ancak Products sayfası gözle görülür şekilde gecikmeli açılır | Pass |
| TC-LOGIN-16 | `error_user` ile giriş | Kullanıcı login sayfasında | 1. Kullanıcı adını gir<br>2. Geçerli şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `error_user`<br>Şifre: `secret_sauce` | Giriş akışında sorun olmadan başarılı olur | Pass |
| TC-LOGIN-17 | `visual_user` ile giriş | Kullanıcı login sayfasında | 1. Kullanıcı adını gir<br>2. Geçerli şifreyi gir<br>3. Login'e tıkla | Kullanıcı adı: `visual_user`<br>Şifre: `secret_sauce` | Giriş başarılı olur ancak ürün fiyatları/düzeni yanlış görüntülenir (bilinen görsel hata) | Pass (hata gözlemlendi) |
| TC-LOGIN-18 | Başarılı girişten sonra tarayıcı geri tuşu | Kullanıcı başarıyla giriş yapmış | 1. Başarıyla giriş yap<br>2. Tarayıcının Geri tuşuna tıkla | - | Kullanıcı login sayfasına geri yönlendirilir | Pass |

## Notlar / Kapsam Gözlemleri

- Şifre alanında göster/gizle (show/hide) butonu yok.
- Login sayfasında "Kayıt Ol" (Register) butonu yok.
- "Şifremi Unuttum" (Forgot password) linki yok.
- CAPTCHA / "Robot değilim" doğrulaması yok.
- "Beni Hatırla" (Remember me) checkbox'ı yok.

## Kanıtlar (Ekran Görüntüleri)

| Test Senaryosu | Ekran Görüntüsü |
|-----------------|------------------|
| TC-LOGIN-01 (başarılı giriş) | [screenshots/successful-login.png](screenshots/successful-login.png) |
| TC-LOGIN-02 (geçersiz kullanıcı adı) | [screenshots/invalid-username-error.png](screenshots/invalid-username-error.png) |
| TC-LOGIN-04 (kilitli kullanıcı) | [screenshots/locked-out-user-error.png](screenshots/locked-out-user-error.png) |

## İlgili Bug Raporları

- [BUG-001: `problem_user` için ürün görselleri bozuk/aynı](../bug-reports/BUG-001-problem_user-broken-images.md) (TC-LOGIN-14)
- [BUG-002: `visual_user` için ürün fiyatları/düzeni yanlış](../bug-reports/BUG-002-visual_user-wrong-prices.md) (TC-LOGIN-17)
