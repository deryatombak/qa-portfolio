# BUG-001: Product images are broken/identical for `problem_user`

**Severity:** Major
**Priority:** Medium
**Environment:** Chrome, Windows, https://www.saucedemo.com
**Found By:** Derya
**Date:** 2026-12-13

## Steps to Reproduce
1. Go to the Saucedemo login page.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. Observe the product images on the Products (inventory) page.

## Expected Result
Each product should display its own correct, unique image (same as for `standard_user`).

## Actual Result
All product images are replaced with the same incorrect image (a dog holding a tennis ball) instead of the actual product photos.

## Screenshots
- Actual (bug): `screenshots/problem_user-broken-images.png`
- Expected (reference, `standard_user`): `screenshots/standard_user-correct-images-reference.png`

## Notes
Login itself succeeds without error; the defect is isolated to the product images on the inventory page, not the login flow.

---

# BUG-001 (Türkçe): `problem_user` için ürün görselleri bozuk/aynı

**Önem Derecesi (Severity):** Major
**Öncelik (Priority):** Medium
**Ortam:** Chrome, Windows, https://www.saucedemo.com
**Bulan:** Derya
**Tarih:** 2026-12-13

## Yeniden Oluşturma Adımları
1. Saucedemo login sayfasına git.
2. Kullanıcı adı `problem_user`, şifre `secret_sauce` olarak gir.
3. Login'e tıkla.
4. Products (inventory) sayfasındaki ürün görsellerini incele.

## Beklenen Sonuç
Her ürün kendi doğru ve benzersiz görselini göstermeli (tıpkı `standard_user` ile olduğu gibi).

## Gerçek Sonuç
Tüm ürün görselleri, gerçek ürün fotoğrafları yerine aynı yanlış görselle (top tutan bir köpek) değiştiriliyor.

## Ekran Görüntüleri
- Gerçek (hatalı): `screenshots/problem_user-broken-images.png`
- Beklenen (referans, `standard_user`): `screenshots/standard_user-correct-images-reference.png`

## Notlar
Giriş işleminin kendisi hatasız tamamlanıyor; hata login akışında değil, inventory sayfasındaki ürün görsellerinde.
