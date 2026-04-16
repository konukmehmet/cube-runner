# 3D Cube Runner Oyunu

## Konsept & Vizyon
Hızlı tempolu, neon retro-futuristik bir 3D endless runner oyunu. Oyuncu kontrol ettiği küp ile karşıdan gelen engellerden kaçınarak mümkün olduğunca uzun süre hayatta kalmaya çalışır. Minimalist ama etkileyici görsel tasarım.

## Kontroller
- **A / Sol Ok**: Sola hareket
- **D / Sağ Ok**: Sağa hareket  
- **W / Yukarı Ok**: Yukarı hareket
- **S / Aşağı Ok**: Aşağı hareket
- **Space**: Başlat / Yeniden başlat

## Oyun Mekanikleri
1. Oyuncu sabit bir şeritte ileri doğru hareket eder (otomatik ilerleme)
2. Engeller önden gelir ve oyuncu X ve Y ekseninde dodge yapar
3. Her başarılı dodge +10 puan
4. Hız zamanla artar
5. Çarpışma = Oyun biter

## Görsel Tasarım
- **Tema**: Cyberpunk / Neon
- **Arka plan**: Koyu mor-siyah gradient
- **Oyuncu küpü**: Parlak cyan neon glow
- **Engeller**: Kırmızı/turuncu neon
- **Zemin**: Grid çizgileri ile neon çizgili
- **Parçacık efektleri**: Çarpışma ve dodge için

## Teknik
- Three.js (CDN)
- Tek HTML dosyası
- Mobil desteği (dokunmatik kontroller)
