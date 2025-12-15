# Sistem 2: Oyuncu Gelişimi ve Antrenman

## Gelişim Mekanikleri

### Yaş ve Potansiyel Sistemi
```
Gelişim Eğrisi:
- 16-21 yaş: Hızlı gelişim (%15-25 artış/sezon)
- 22-27 yaş: Orta gelişim (%5-15 artış/sezon)  
- 28-32 yaş: Yavaş gelişim (%0-5 artış/sezon)
- 33+ yaş: Düşüş (-2% ile +2% arası/sezon)

Potansiyel Seviyeleri:
- Dünya Klasmanı: 90-99 potansiyel
- Elit: 80-89 potansiyel
- İyi: 70-79 potansiyel
- Ortalama: 60-69 potansiyel
```

## Antrenman Sistemi

### Haftalık Antrenman Programı
```
Antrenman Türleri:
1. Teknik Antrenman
   - Şut çalışması
   - Pas çalışması  
   - Çalım çalışması
   - Kafa vuruşu

2. Fiziksel Antrenman
   - Hız çalışması
   - Güç çalışması
   - Dayanıklılık çalışması

3. Taktik Antrenman
   - Pozisyon alma
   - Oyun görüşü
   - Takım çalışması

4. Dinlenme
   - Sakatlık riski azaltır
   - Form korur
```

### Antrenman Etkisi Hesaplama
```javascript
class TrainingSystem {
    calculateTrainingEffect(player, trainingType, intensity) {
        let baseGain = intensity * 0.1; // 0-1 arası
        let ageMultiplier = this.getAgeMultiplier(player.age);
        let potentialLimit = this.checkPotentialLimit(player);
        let fatigueEffect = this.calculateFatigue(player);
        
        let finalGain = baseGain * ageMultiplier * potentialLimit * fatigueEffect;
        
        return Math.min(finalGain, 2.0); // Maksimum 2 puan artış
    }
    
    getAgeMultiplier(age) {
        if (age <= 21) return 1.5;
        if (age <= 27) return 1.0;
        if (age <= 32) return 0.7;
        return 0.3;
    }
}
```

## Maç Performansı Etkisi

### Performans Değerlendirme
```
Maç Notu Sistemi (1-10):
- 9-10: Mükemmel (+0.3 gelişim bonusu)
- 7-8: İyi (+0.1 gelişim bonusu)
- 5-6: Ortalama (bonus yok)
- 3-4: Kötü (-0.1 gelişim cezası)
- 1-2: Çok Kötü (-0.3 gelişim cezası)

Performans Faktörleri:
- Gol atmak: +0.5 puan
- Asist yapmak: +0.3 puan
- Başarılı pas oranı: %90+ → +0.2 puan
- Başarılı çalım: Her biri +0.1 puan
- Kart görmek: -0.2 puan
- Penaltı kaçırmak: -0.5 puan
```

## Sakatlık Sistemi

### Sakatlık Türleri ve Süreleri
```
Hafif Sakatlıklar (1-2 hafta):
- Kas gerginliği
- Küçük burkulmalar
- Yorgunluk

Orta Sakatlıklar (3-8 hafta):
- Kas yırtılması
- Burkulma
- Çıkık

Ağır Sakatlıklar (3-12 ay):
- Bağ kopması
- Kırık
- Ameliyat gerektiren durumlar

Sakatlık Risk Faktörleri:
- Yaş (30+ yaş risk artışı)
- Yorgunluk seviyesi
- Antrenman yoğunluğu
- Oyun stili (agresif oyun riski artırır)
```