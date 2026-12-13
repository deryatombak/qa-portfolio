# BUG-002: Product prices/layout are incorrect for `visual_user`

**Severity:** Major
**Priority:** Medium
**Environment:** Chrome, Windows, https://www.saucedemo.com
**Found By:** Derya
**Date:** 2026-12-13

## Steps to Reproduce
1. Go to the Saucedemo login page.
2. Enter username `visual_user` and password `secret_sauce`.
3. Click Login.
4. Observe the product prices and page layout on the Products (inventory) page.

## Expected Result
Product prices should match the standard values shown for `standard_user` (e.g. Sauce Labs Backpack = $29.99, Sauce Labs Bike Light = $9.99).

## Actual Result
Product prices are displayed incorrectly (e.g. $70.12, $16.56 instead of the standard values), and the page layout appears visually inconsistent.

## Screenshots
- Actual (bug): `screenshots/visual_user-wrong-prices.png`
- Expected (reference, `standard_user`): `screenshots/standard_user-correct-images-reference.png`

## Notes
Login itself succeeds without error; the defect is a visual/display issue on the inventory page, not the login flow.

---

# BUG-002 (Türkçe): `visual_user` için ürün fiyatları/düzeni yanlış

**Önem Derecesi (Severity):** Major
**Öncelik (Priority):** Medium
**Ortam:** Chrome, Windows, https://www.saucedemo.com
**Bulan:** Derya
**Tarih:** 2026-12-13

## Yeniden Oluşturma Adımları
1. Saucedemo login sayfasına git.
2. Kullanıcı adı `visual_user`, şifre `secret_sauce` olarak gir.
3. Login'e tıkla.
4. Products (inventory) sayfasındaki ürün fiyatlarını ve sayfa düzenini incele.

## Beklenen Sonuç
Ürün fiyatları, `standard_user` için gösterilen standart değerlerle eşleşmeli (örn. Sauce Labs Backpack = $29.99, Sauce Labs Bike Light = $9.99).

## Gerçek Sonuç
Ürün fiyatları yanlış görüntüleniyor (standart değerler yerine örn. $70.12, $16.56), ayrıca sayfa düzeni görsel olarak tutarsız görünüyor.

## Ekran Görüntüleri
- Gerçek (hatalı): `screenshots/visual_user-wrong-prices.png`
- Beklenen (referans, `standard_user`): `screenshots/standard_user-correct-images-reference.png`

## Notlar
Giriş işleminin kendisi hatasız tamamlanıyor; hata login akışında değil, inventory sayfasındaki görsel/fiyat gösteriminde.
