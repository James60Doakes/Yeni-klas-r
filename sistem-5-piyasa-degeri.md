# Sistem 5: Piyasa Değeri Sistemi

## Piyasa Değeri Hesaplama Algoritması

### Temel Değer Hesaplama
```javascript
class MarketValueSystem {
    calculateMarketValue(player) {
        let baseValue = this.calculateBaseValue(player);
        let ageMultiplier = this.getAgeMultiplier(player.age);
        let performanceMultiplier = this.getPerformanceMultiplier(player);
        let leagueMultiplier = this.getLeagueMultiplier(player.currentLeague);
        let positionMultiplier = this.getPositionMultiplier(player.position);
        
        let finalValue = baseValue * ageMultiplier * performanceMultiplier * 
                        leagueMultiplier * positionMultiplier;
        
        return Math.round(finalValue);
    }
    
    calculateBaseValue(player) {
        // Ortalama istatistik bazlı temel değer
        let avgStat = this.calculateAverageStats(player);
        let baseValue = Math.pow(avgStat, 2.5) * 1000; // Üstel artış
        
        return Math.max(50000, baseValue); // Minimum 50k
    }
}
```

### Yaş Faktörü
```
Yaş Çarpanları:
- 16-18 yaş: 0.3-0.6 (Potansiyel odaklı)
- 19-21 yaş: 0.7-1.2 (Gelişim dönemi)
- 22-25 yaş: 1.0-1.5 (Altın çağ başlangıcı)
- 26-28 yaş: 1.3-1.8 (Zirvede)
- 29-31 yaş: 1.0-1.3 (Deneyim dönemi)
- 32-34 yaş: 0.6-0.9 (Düşüş başlangıcı)
- 35+ yaş: 0.2-0.5 (Veteran)

Özel Durumlar:
- Kaleciler: +2 yaş toleransı (daha geç zirve)
- Hızlı oyuncular: -1 yaş toleransı (erken düşüş)
```

### Performans Faktörü
```javascript
class PerformanceTracker {
    calculatePerformanceMultiplier(player) {
        let recentForm = this.getRecentForm(player, 10); // Son 10 maç
        let seasonStats = this.getSeasonStats(player);
        let careerStats = this.getCareerStats(player);
        
        // Ağırlıklı performans hesaplama
        let performanceScore = (recentForm * 0.5) + 
                              (seasonStats * 0.3) + 
                              (careerStats * 0.2);
        
        // 0.5 ile 2.0 arası çarpan
        return Math.max(0.5, Math.min(2.0, performanceScore / 50));
    }
    
    getRecentForm(player, matchCount) {
        let matches = player.recentMatches.slice(-matchCount);
        let totalRating = matches.reduce((sum, match) => sum + match.rating, 0);
        return totalRating / matches.length;
    }
    
    getSeasonStats(player) {
        let stats = player.currentSeasonStats;
        let positionWeight = this.getPositionWeights(player.position);
        
        // Pozisyona göre ağırlıklı puan
        let score = (stats.goals * positionWeight.goals) +
                   (stats.assists * positionWeight.assists) +
                   (stats.cleanSheets * positionWeight.cleanSheets) +
                   (stats.averageRating * positionWeight.rating);
        
        return score;
    }
}
```

### Lig Faktörü
```
Lig Çarpanları:
Tier 1 Ligler (x2.0-2.5):
- Premier League: 2.5
- La Liga: 2.4
- Bundesliga: 2.3
- Serie A: 2.2
- Ligue 1: 2.0

Tier 2 Ligler (x1.5-1.9):
- Eredivisie: 1.8
- Primeira Liga: 1.7
- Championship: 1.6

Tier 3 Ligler (x1.0-1.4):
- Süper Lig: 1.3
- Liga MX: 1.2
- MLS: 1.1

Alt Ligler (x0.5-0.9):
- League One: 0.8
- 2. Bundesliga: 0.9
```

### Pozisyon Faktörü
```
Pozisyon Çarpanları:
- Striker: 1.3 (Gol değerli)
- Kanat: 1.2 (Hız ve yaratıcılık)
- Ofansif Orta Saha: 1.25 (Yaratıcılık)
- Merkez Orta Saha: 1.1 (Dengeli)
- Defansif Orta Saha: 1.0 (Standart)
- Bek: 0.9 (Daha az değerli)
- Stoper: 1.0 (Önemli pozisyon)
- Kaleci: 0.8 (Özel piyasa)
```

## Dinamik Değer Değişimi

### Haftalık Güncelleme Sistemi
```javascript
class ValueUpdateSystem {
    weeklyUpdate(player) {
        let currentValue = player.marketValue;
        let performanceChange = this.calculatePerformanceChange(player);
        let ageChange = this.calculateAgeChange(player);
        let marketTrends = this.getMarketTrends(player.position);
        let injuryEffect = this.getInjuryEffect(player);
        
        let totalChange = performanceChange + ageChange + marketTrends + injuryEffect;
        
        // Maksimum %10 değişim sınırı
        totalChange = Math.max(-0.1, Math.min(0.1, totalChange));
        
        let newValue = currentValue * (1 + totalChange);
        return Math.round(newValue);
    }
    
    calculatePerformanceChange(player) {
        let lastMatch = player.lastMatch;
        if (!lastMatch) return 0;
        
        let ratingChange = (lastMatch.rating - 6.5) * 0.02; // 6.5 ortalama
        let goalBonus = lastMatch.goals * 0.03;
        let assistBonus = lastMatch.assists * 0.02;
        
        return ratingChange + goalBonus + assistBonus;
    }
}
```

### Özel Durumlar

#### Transfer Spekülasyonları
```
Spekülasyon Etkisi:
- Büyük kulüp ilgisi: +5% ile +15%
- Transfer söylentileri: +2% ile +8%
- Sözleşme yenileme: -2% ile +5%
- Transfer listesi: -10% ile -20%

Medya Etkisi:
- Pozitif haber: +1% ile +5%
- Negatif haber: -1% ile -8%
- Skandal: -5% ile -25%
```

#### Sakatlık Etkisi
```javascript
class InjuryValueEffect {
    calculateInjuryEffect(player) {
        if (!player.isInjured) return 0;
        
        let injuryType = player.currentInjury.type;
        let duration = player.currentInjury.expectedWeeks;
        
        switch(injuryType) {
            case 'MINOR':
                return -0.02 * duration; // Hafif düşüş
            case 'MODERATE':
                return -0.05 * duration; // Orta düşüş
            case 'MAJOR':
                return -0.15 * duration; // Büyük düşüş
            case 'CAREER_THREATENING':
                return -0.5; // Dramatik düşüş
        }
    }
}
```

## Piyasa Değeri Kategorileri

### Değer Aralıkları
```
Süperstar (£100M+):
- Dünya klasmanı oyuncular
- 25-28 yaş arası zirvede
- Top 5 ligde oynuyor

Yıldız (£50M-£100M):
- Elit seviye oyuncular
- Takımının yıldızı
- Milli takım düzenli

Kaliteli (£20M-£50M):
- İyi seviye oyuncular
- Takımın önemli parçası
- Gelişim potansiyeli var

Ortalama (£5M-£20M):
- Orta seviye oyuncular
- Takımda düzenli oynuyor
- Stabil performans

Genç Yetenek (£1M-£10M):
- 16-21 yaş arası
- Yüksek potansiyel
- Az deneyim

Veteran (£500K-£5M):
- 32+ yaş
- Deneyimli
- Düşen performans
```