# Sistem 3: Maç İçi Kontrol Sistemi

## Kontrol Şeması

### Temel Kontroller
```
Tuş Atamaları:
- A Tuşu: Şut / Kafa Vuruşu
- B Tuşu: Pas (Kısa/Uzun - basma süresine göre)
- X Tuşu: Çalım / Skill Move
- Y Tuşu: Müdahale / Pressing
- Sol Analog: Hareket
- Sağ Analog: Pas/Şut yönü
- LT/RT: Sprint / Yavaş hareket
```

### Kontekstüel Kontroller
```
Topa Sahipken:
- A: Şut (güç çubuğu ile)
- B: Pas (süreye göre kısa/uzun)
- X: Çalım hareketi
- Y: Topu koruma

Topa Sahip Değilken:
- A: Kafa vuruşu (hava topu)
- B: Oyuncu değiştirme
- X: Koşu (pozisyon alma)
- Y: Müdahale/Pressing
```

## Oyun Mekaniği Detayları

### Şut Sistemi
```javascript
class ShootingSystem {
    calculateShot(player, inputPower, direction, situation) {
        let shotPower = player.stats.shotPower * (inputPower / 100);
        let shotAccuracy = player.stats.shotAccuracy;
        let pressure = this.calculatePressure(situation);
        let distance = this.calculateDistance(player.position, goal);
        
        // Şut gücü hesaplama
        let finalPower = shotPower * (1 - pressure * 0.3);
        
        // İsabet hesaplama
        let accuracy = shotAccuracy * (1 - distance * 0.01) * (1 - pressure * 0.2);
        
        return {
            power: finalPower,
            accuracy: accuracy,
            direction: this.applyAccuracyToDirection(direction, accuracy)
        };
    }
}
```

### Pas Sistemi
```javascript
class PassingSystem {
    executePass(player, target, power, direction) {
        let passAccuracy = player.stats.shortPass; // veya longPass
        let distance = this.calculateDistance(player, target);
        let pressure = this.calculateDefensivePressure(player);
        
        // Pas başarı oranı
        let successRate = passAccuracy * (1 - distance * 0.005) * (1 - pressure * 0.3);
        
        if (Math.random() < successRate / 100) {
            return this.successfulPass(target, power);
        } else {
            return this.failedPass(direction, power);
        }
    }
}
```

### Çalım Sistemi
```javascript
class DribblingSystem {
    executeDribble(player, direction, skillType) {
        let dribbleSkill = player.stats.dribbling;
        let defenderSkill = this.getNearestDefender().stats.tackling;
        let speed = player.stats.pace;
        
        // Çalım başarı hesaplama
        let successChance = (dribbleSkill - defenderSkill + speed * 0.3) / 100;
        successChance = Math.max(0.1, Math.min(0.9, successChance));
        
        if (Math.random() < successChance) {
            return this.successfulDribble(direction);
        } else {
            return this.failedDribble();
        }
    }
}
```

## Yapay Zeka Takım Arkadaşları

### Takım Arkadaşı Davranışları
```
Hücum Pozisyonları:
- Forvetler: Kale önünde pozisyon alır
- Kanat oyuncuları: Yan koridorları kullanır
- Orta sahalar: Pas seçenekleri sunar
- Defanslar: Destek pozisyonu alır

Savunma Pozisyonları:
- Pressing: Topa yakın oyuncular baskı yapar
- Marking: Adam adama savunma
- Bölge savunması: Alan kontrolü
- Geri çekilme: Kompakt savunma
```

### AI Karar Verme Sistemi
```javascript
class TeamAI {
    makeDecision(player, gameState) {
        let situation = this.analyzeSituation(gameState);
        
        switch(situation.type) {
            case 'ATTACK':
                return this.planAttack(player, situation);
            case 'DEFENSE':
                return this.planDefense(player, situation);
            case 'TRANSITION':
                return this.planTransition(player, situation);
        }
    }
    
    planAttack(player, situation) {
        if (player.position === 'FORWARD') {
            return this.findScoringPosition();
        } else if (player.position === 'MIDFIELDER') {
            return this.findPassingLane();
        }
        // ... diğer pozisyonlar
    }
}
```

## Maç Atmosferi ve Feedback

### Görsel ve Ses Geri Bildirimleri
```
Başarılı Aksiyonlar:
- Güzel pas: Yeşil ok efekti
- Başarılı çalım: Parıltı efekti  
- Gol: Kamera açısı değişimi, ses efekti

Başarısız Aksiyonlar:
- Kötü pas: Kırmızı X işareti
- Başarısız çalım: Titreşim efekti
- Kaçan şut: Yavaş çekim replay

Seyirci Tepkileri:
- İyi oyun: Alkış sesi
- Kötü oyun: Islıklama
- Gol: Coşku sesi
```