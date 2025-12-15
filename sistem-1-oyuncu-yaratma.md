# Sistem 1: Oyuncu Yaratma ve Temel Özellikler

## Temel Bilgiler
```
Oyuncu Özellikleri:
- İsim: String (Oyuncu girişi)
- Yaş: 16-18 arası (Başlangıç)
- Boy: 160-200 cm arası
- Kilo: 60-100 kg arası
- Ayak Tercihi: Sol/Sağ/İki ayak
- Mevki: Kaleci, Defans, Orta Saha, Forvet
```

## İstatistik Sistemi (0-100 arası)

### Temel İstatistikler
```
Teknik Yetenekler:
- Şut Gücü (0-100)
- Şut Isabeti (0-100)
- Kısa Pas (0-100)
- Uzun Pas (0-100)
- İlk Dokunuş (0-100)
- Çalım (0-100)

Fiziksel Özellikler:
- Hız (0-100)
- İvme (0-100)
- Güç (0-100)
- Zıplama (0-100)
- Dayanıklılık (0-100)
- Denge (0-100)

Zihinsel Özellikler:
- Pozisyon Alma (0-100)
- Oyun Görüşü (0-100)
- Konsantrasyon (0-100)
- Liderlik (0-100)

Savunma:
- Müdahale (0-100)
- Marking (0-100)
- Kafa Vuruşu (0-100)
```

## Başlangıç İstatistik Dağılımı

### Yetenek Puanı Sistemi
```
Toplam Başlangıç Puanı: 300-400 puan
- Çok Yetenekli: 380-400 puan
- Yetenekli: 340-379 puan  
- Ortalama: 300-339 puan

Mevki Bonusları:
- Kaleci: Refleks +10, Pozisyon +10
- Defans: Müdahale +10, Kafa +10
- Orta Saha: Pas +10, Oyun Görüşü +10
- Forvet: Şut +10, Çalım +10
```

## Pseudo-Code: Oyuncu Yaratma
```javascript
class Player {
    constructor(name, age, position) {
        this.name = name;
        this.age = age;
        this.position = position;
        this.height = randomBetween(160, 200);
        this.weight = calculateIdealWeight(this.height);
        this.footPreference = randomChoice(['Left', 'Right', 'Both']);
        
        // İstatistikleri oluştur
        this.stats = generateInitialStats(position);
        this.potential = calculatePotential();
        this.marketValue = calculateInitialValue();
    }
    
    generateInitialStats(position) {
        let totalPoints = randomBetween(300, 400);
        let stats = distributePoints(totalPoints, position);
        return applyPositionBonuses(stats, position);
    }
}
```