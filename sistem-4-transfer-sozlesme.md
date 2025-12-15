# Sistem 4: Transfer ve Sözleşme Sistemi

## Transfer Mekaniği

### Transfer Penceresi Sistemi
```
Transfer Dönemleri:
- Yaz Transferi: Haziran - Ağustos (Ana dönem)
- Kış Transferi: Ocak (Kısıtlı dönem)
- Serbest Transfer: Sözleşmesi biten oyuncular (Her zaman)

Transfer Türleri:
1. Bonservis Transferi: Kulüp bedeli öder
2. Kiralık Transfer: Geçici transfer (1 sezon)
3. Serbest Transfer: Sözleşmesi bitmiş oyuncular
4. Takas: Oyuncu değişimi
```

### Transfer Teklifi Sistemi
```javascript
class TransferSystem {
    generateOffer(player, interestedClub) {
        let baseOffer = player.marketValue;
        let clubBudget = interestedClub.transferBudget;
        let playerWage = this.calculateWageOffer(player, interestedClub);
        let contractLength = this.determineContractLength(player.age);
        
        // Kulüp seviyesine göre teklif ayarlama
        let clubPrestige = interestedClub.prestige;
        let offerMultiplier = this.getOfferMultiplier(clubPrestige);
        
        return {
            transferFee: Math.min(baseOffer * offerMultiplier, clubBudget),
            weeklyWage: playerWage,
            contractYears: contractLength,
            bonuses: this.calculateBonuses(player, interestedClub),
            releaseClause: baseOffer * 1.5
        };
    }
    
    calculateWageOffer(player, club) {
        let baseWage = player.marketValue / 1000; // Haftalık maaş
        let clubMultiplier = club.wageStructure;
        let positionMultiplier = this.getPositionMultiplier(player.position);
        
        return baseWage * clubMultiplier * positionMultiplier;
    }
}
```

## Sözleşme Sistemi

### Sözleşme Bileşenleri
```
Temel Maaş:
- Haftalık ödeme (£1,000 - £500,000)
- Kulüp seviyesine göre değişir

Bonuslar:
- Gol bonusu: £1,000 - £50,000 per gol
- Asist bonusu: £500 - £25,000 per asist
- Temiz çarşaf: £500 - £10,000 (kaleci/defans)
- Maç bonusu: £500 - £20,000 per maç
- Sezon sonu bonusu: Hedeflere göre

Madde Örnekleri:
- Şampiyonluk bonusu: £100,000 - £1,000,000
- Avrupa kupası bonusu: £50,000 - £500,000
- Milli takım bonusu: £10,000 - £100,000
- Satış payı: %5-20 gelecek transferden
```

### Sözleşme Müzakeresi
```javascript
class ContractNegotiation {
    negotiateContract(player, club, initialOffer) {
        let playerDemands = this.calculatePlayerDemands(player);
        let clubLimits = this.getClubLimits(club);
        
        // Müzakere faktörleri
        let factors = {
            playerForm: player.currentForm,
            clubNeed: this.assessClubNeed(club, player.position),
            marketCompetition: this.getMarketCompetition(player),
            playerAmbition: player.ambition,
            clubPrestige: club.prestige
        };
        
        return this.calculateFinalOffer(initialOffer, playerDemands, factors);
    }
    
    calculatePlayerDemands(player) {
        return {
            minWage: player.marketValue / 800, // Minimum haftalık maaş
            contractLength: this.preferredContractLength(player.age),
            releaseClause: player.marketValue * 2,
            bonusExpectations: this.calculateBonusExpectations(player)
        };
    }
}
```

## Kulüp İlgisi ve Scouting

### Scouting Sistemi
```
Scout Raporu Faktörleri:
- Mevcut performans (son 10 maç)
- Potansiyel değerlendirme
- Yaş ve fiziksel durum
- Karakter özellikleri
- Takıma uyum

İlgi Seviyeleri:
1. Takip Ediyor: Düzenli izleme
2. İlgileniyor: Ön görüşmeler
3. Teklif Hazırlıyor: Resmi teklif yakın
4. Teklif Yapıyor: Aktif müzakere
5. Anlaşma Yakın: Son detaylar
```

### Kulüp Kategorileri ve Transfer Davranışları
```javascript
class ClubBehavior {
    getTransferStrategy(club) {
        switch(club.tier) {
            case 'ELITE':
                return {
                    targetAge: [22, 28],
                    minRating: 75,
                    maxFee: 100000000,
                    preferredPositions: ['ST', 'CAM', 'CB'],
                    strategy: 'GALACTICO'
                };
                
            case 'MID_TABLE':
                return {
                    targetAge: [20, 30],
                    minRating: 65,
                    maxFee: 25000000,
                    preferredPositions: 'ALL',
                    strategy: 'BALANCED'
                };
                
            case 'LOWER_LEAGUE':
                return {
                    targetAge: [18, 35],
                    minRating: 50,
                    maxFee: 5000000,
                    preferredPositions: 'ALL',
                    strategy: 'BARGAIN_HUNTING'
                };
        }
    }
}
```

## Transfer Kararı Faktörleri

### Oyuncu Karar Verme Sistemi
```
Karar Faktörleri (Ağırlıklı):
- Maaş Artışı: %30
- Kulüp Prestiji: %25  
- Oyun Süresi Garantisi: %20
- Şampiyonluk Şansı: %15
- Coğrafi Konum: %10

Özel Durumlar:
- Genç oyuncu: Oyun süresi daha önemli
- Yaşlı oyuncu: Maaş daha önemli
- Yıldız oyuncu: Prestij daha önemli
- Yedek oyuncu: Oyun süresi çok önemli
```