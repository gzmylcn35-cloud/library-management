
# 1. Klasörü bir Git deposu haline getir
git init

# 2. Tüm dosyaları (kod, şema ve README) sahneye ekle
git add .

# 3. Anlamlı bir ilk commit mesajı oluştur (Değerlendirmeye dâhildir!)
git commit -m "İlk commit: Kütüphane Yönetim Sistemi projesi tamamlandı"

# 4. Ana dalın adını 'main' olarak ayarla
git branch -M main

# 5. Yerel deponu GitHub'daki depona bağla (Kopyaladığın linki buraya yapıştır)
git remote add origin BURAYA_KOPYALADIGIN_GITHUB_LINKINI_YAPISTIR

# 6. Kodları GitHub'a gönder (push et)
git push -u origin main
