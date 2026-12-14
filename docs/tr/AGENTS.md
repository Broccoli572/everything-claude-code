# Everything Claude Code (ECC) — Agent Talimatları

Sürüm için [package.json](../../package.json) dosyasına bakın. Etkin ortamda kullanılabilen rolleri ve becerileri kontrol edin.

## Temel İlkeler

1. **İş bölümü** — Yalnızca yetki verilmişse ve uygun roller varsa bağımsız işleri devredin.
2. **Test-Odaklı** — Uygulamadan önce testler yazın, %80+ kapsama gereklidir
3. **Güvenlik-Öncelikli** — Güvenlikten asla taviz vermeyin; tüm girdileri doğrulayın
4. **Değişmezlik** — Her zaman yeni nesneler oluşturun, mevcut olanları asla değiştirmeyin
5. **Çalıştırmadan Önce Planlayın** — Karmaşık özellikleri kod yazmadan önce planlayın

Küçük değişiklikleri doğrudan yapın. Paralel işlerde yazma çakışmalarını önleyin. Bir rol yoksa kontrolü kendiniz yapın ve bekleyen zorunlu bağımsız incelemeleri bildirin.

## Güvenlik Kuralları

**HERHANGİ BİR committen önce:**
- Sabit kodlanmış sırlar yok (API anahtarları, şifreler, tokenlar)
- Tüm kullanıcı girdileri doğrulanmış
- SQL injection koruması (parametreli sorgular)
- XSS koruması (sanitize edilmiş HTML)
- CSRF koruması etkin
- Kimlik doğrulama/yetkilendirme doğrulanmış
- Tüm endpointlerde hız sınırlama
- Hata mesajları hassas veri sızdırmıyor

Sırları ortam değişkenlerinde veya bir sır yöneticisinde tutun. Başlangıçta doğrulayın. Güvenlik sorununda etkilenen işlemleri durdurun ve hassas verileri gizleyerek inceleme başlatın. Kritik sorunları düzeltin ve benzerlerini arayın. Açığa çıkan sırları yetkili süreçle hemen yenileyin veya sorumlu kişiye derhal bildirin.

## Kodlama Stili

**Değişmezlik (KRİTİK):** Her zaman yeni nesneler oluşturun, asla değiştirmeyin. Değişiklikler uygulanmış yeni kopyalar döndürün.

**Dosya organizasyonu:** Az sayıda büyük dosya yerine çok sayıda küçük dosya. Tipik 200-400 satır, maksimum 800. Tipe göre değil, özelliğe/alana göre düzenleyin. Yüksek bağlılık, düşük bağımlılık.

**Hata yönetimi:** Her seviyede hataları ele alın. UI kodunda kullanıcı dostu mesajlar sağlayın. Sunucu tarafında detaylı bağlamı loglayın. Hataları asla sessizce yutmayın.

**Girdi doğrulama:** Sistem sınırlarında tüm kullanıcı girdilerini doğrulayın. Şema tabanlı doğrulama kullanın. Net mesajlarla hızlı başarısız olun. Harici verilere asla güvenmeyin.

**Kod kalite kontrol listesi:**
- Fonksiyonlar küçük (<50 satır), dosyalar odaklı (<800 satır)
- Derin iç içe geçme yok (>4 seviye)
- Düzgün hata yönetimi, sabit kodlanmış değerler yok
- Okunabilir, iyi adlandırılmış tanımlayıcılar

## Test Gereksinimleri

**Minimum kapsama: %80**

Test tipleri (hepsi gereklidir):
1. **Unit testler** — Bireysel fonksiyonlar, yardımcı programlar, bileşenler
2. **Integration testler** — API endpointleri, veritabanı işlemleri
3. **E2E testler** — Kritik kullanıcı akışları

**TDD iş akışı (zorunlu):**
1. Önce test yaz (KIRMIZI) — test BAŞARISIZ olmalı
2. Minimal uygulama yaz (YEŞİL) — test BAŞARILI olmalı
3. Yeniden düzenle (İYİLEŞTİR) — %80+ kapsama doğrula

Başarısızlık sorunlarını giderin: test izolasyonunu kontrol edin → mocklarını doğrulayın → uygulamayı düzeltin (testleri değil, testler yanlış olmadıkça).

## Geliştirme İş Akışı

1. Karmaşık işler için riskleri ve bağımlılıkları belirleyin.
2. Yukarıdaki test gereksinimlerine uyun.
3. Değişiklikleri inceleyin ve kritik veya yüksek öncelikli sorunları giderin.
4. **Bilgiyi doğru yerde yakalayın**
   - Kişisel bellek için izin alın. Hassas bilgileri kaydetmeyin.
   - Takım/proje bilgisi (mimari kararlar, API değişiklikleri, runbook'lar) → projenin mevcut doküman yapısı
   - Mevcut görev zaten ilgili dokümanları veya kod yorumlarını üretiyorsa, aynı bilgiyi başka yerde çoğaltmayın
   - Açık bir proje doküman konumu yoksa, yeni bir üst düzey dosya oluşturmadan önce sorun
5. Commit, push ve PR açma işlemlerini yalnızca her biri için verilen yetki kapsamında yapın.

## Git İş Akışı

**Commit formatı:** `<type>: <description>` — Tipler: feat, fix, refactor, docs, test, chore, perf, ci

PR özetini hedef dala göre tüm farkları ve test planını içerecek şekilde yazın. Mevcut arayüzleri koruyun. Yeni şablonların lisansını ve güvenliğini kontrol edin. Bağlam daraldığında veya işi devrederken kararları, yolları, eksik kontrolleri ve sonraki adımı özetleyin. Önce ilk anlamlı hatayı düzeltip tekrar test edin.

## Başarı Metrikleri

- Tüm testler %80+ kapsama ile geçer
- Güvenlik açığı yoktur
- Kod okunabilir ve sürdürülebilirdir
- Performans kabul edilebilirdir
- Kullanıcı gereksinimleri karşılanmıştır
