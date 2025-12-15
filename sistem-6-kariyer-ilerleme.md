# Sistem 6: Kariyer İlerleme Sistemi

## Kariyer Basamakları

### Lig Hiyerarşisi
```
Kariyer Yolu:
1. Gençlik Akademisi (16-18 yaş)
   - Yerel kulüp akademisi
   - Temel eğitim ve gelişim

2. Alt Lig Takımları (18-22 yaş)
   - 4. Lig, 3. Lig takımları
   - İlk profesyonel deneyim
   - Düşük maaş, yüksek oyun süresi

3. Orta Seviye Takımlar (20-25 yaş)
   - 2. Lig, alt sıra 1. Lig takımları
   - Daha iyi maaş ve imkanlar
   - Rekabet artışı

4. Üst Seviye Takımlar (23-30 yaş)
   - 1. Lig üst sıra takımları
   - Avrupa kupalarına katılım
   - Yüksek maaş ve prestij

5. Elit Takımlar (25-32 yaş)
   - Şampiyonluk adayı takımlar
   - Düzenli Avrupa kupası
   - Maksimum maaş ve prestij
```

### Milli Takım Sistemi
```javascript
class NationalTeamSystem {
    evaluatePlayerForNationalTeam(player) {
        let eligibilityScore = this.calculateEligibility(player);
        let performanceScore = this.calculatePerformance(player);
        let competitionScore = this.calculateCompetition(player);
        
        let totalScore = (eligibilityScore * 0.3) + 
                        (performanceScore * 0.5) + 
                        (competitionScore * 0.2);
        
        return this.determineCallUpStatus(totalScore, player);
    }
    
    calculateEligibility(player) {
        let factors = {
            citizenship: player.nationality === this.country ? 100 : 0,
            age: this.getAgeScore(player.age),
            leagueLevel: this.getLeagueScore(player.currentLeague),
            playingTime: player.seasonStats.minutesPlayed / 3420 * 100 // 38 maç x 90 dk
        };
        
        return (factors.citizenship + factors.age + factors.leagueLevel + factors.playingTime) / 4;
    }
    
    determineCallUpStatus(score, player) {
        if (score >= 85) return 'REGULAR_STARTER';
        if (score >= 75) return 'SQUAD_PLAYER';
        if (score >= 65) return 'OCCASIONAL_CALLUP';
        if (score >= 55) return 'YOUTH_TEAMS';
        return 'NOT_SELECTED';
    }
}
```

## Başarı ve Hedef Sistemi

### Kişisel Hedefler
```
Kısa Vadeli Hedefler (1 Sezon):
- X gol atmak
- X asist yapmak
- Takımda düzenli oynama
- Ortalama X not almak
- Sakatlık geçirmemek

Orta Vadeli Hedefler (2-3 Sezon):
- Üst lig takımına transfer
- Milli takıma seçilmek
- Kupa finali oynamak
- Piyasa değerini ikiye katlamak

Uzun Vadeli Hedefler (Kariyer):
- Şampiyonluk kazanmak
- Avrupa kupası kazanmak
- Dünya Kupası'nda oynamak
- 100 milli maç yapmak
- Ballon d'Or adayı olmak
```

### Başarı Ödül Sistemi
```javascript
class AchievementSystem {
    checkAchievements(player) {
        let newAchievements = [];
        
        // Gol başarıları
        if (player.careerStats.goals === 1) {
            newAchievements.push('FIRST_GOAL');
        }
        if (player.careerStats.goals === 50) {
            newAchievements.push('FIFTY_GOALS');
        }
        
        // Maç başarıları
        if (player.careerStats.appearances === 100) {
            newAchievements.push('CENTURY_MAKER');
        }
        
        // Transfer başarıları
        if (player.marketValue >= 50000000) {
            newAchievements.push('FIFTY_MILLION_MAN');
        }
        
        // Takım başarıları
        if (player.trophies.includes('LEAGUE_TITLE')) {
            newAchievements.push('CHAMPION');
        }
        
        return newAchievements;
    }
}
```

## Form ve Moral Sistemi

### Form Sistemi
```
Form Seviyeleri:
- Mükemmel Form (9-10): %+15 tüm istatistiklere
- İyi Form (7-8): %+8 tüm istatistiklere
- Normal Form (5-6): Bonus yok
- Kötü Form (3-4): %-8 tüm istatistiklere
- Berbat Form (1-2): %-15 tüm istatistiklere

Form Etkileyen Faktörler:
- Son maç performansları (%60)
- Oyun süresi (%20)
- Takım başarısı (%10)
- Kişisel yaşam (%10)
```

### Moral Sistemi
```javascript
class MoraleSystem {
    calculateMorale(player) {
        let factors = {
            playingTime: this.getPlayingTimeSatisfaction(player),
            teamSuccess: this.getTeamSuccessSatisfaction(player),
            contractSatisfaction: this.getContractSatisfaction(player),
            managerRelationship: this.getManagerRelationship(player),
            teamMateRelationships: this.getTeamMateRelationships(player)
        };
        
        let weightedMorale = (factors.playingTime * 0.3) +
                           (factors.teamSuccess * 0.2) +
                           (factors.contractSatisfaction * 0.2) +
                           (factors.managerRelationship * 0.15) +
                           (factors.teamMateRelationships * 0.15);
        
        return Math.round(weightedMorale);
    }
    
    getPlayingTimeSatisfaction(player) {
        let expectedMinutes = this.calculateExpectedMinutes(player);
        let actualMinutes = player.seasonStats.minutesPlayed;
        let ratio = actualMinutes / expectedMinutes;
        
        if (ratio >= 0.9) return 100;
        if (ratio >= 0.7) return 80;
        if (ratio >= 0.5) return 60;
        if (ratio >= 0.3) return 40;
        return 20;
    }
}
```

## Emeklilik ve Kariyer Sonu

### Emeklilik Kararı Faktörleri
```
Emeklilik Yaşı:
- Kaleciler: 38-42 yaş
- Saha oyuncuları: 35-40 yaş
- Erken emeklilik: Sakatlık, form kaybı
- Geç emeklilik: Üst seviye performans

Emeklilik Sonrası Seçenekler:
1. Antrenörlük Kariyeri
   - Yardımcı antrenör
   - Genç takım antrenörü
   - Baş antrenör

2. Medya Kariyeri
   - Televizyon yorumcusu
   - Gazete köşe yazarı
   - Radyo programcısı

3. İş Dünyası
   - Futbol ajanı
   - Kulüp yöneticisi
   - Kendi işini kurma

4. Akademi Çalışması
   - Gençlik antrenörü
   - Teknik direktör
   - Akademi müdürü
```

### Kariyer İstatistikleri ve Rekorlar
```javascript
class CareerStats {
    generateCareerSummary(player) {
        return {
            // Temel istatistikler
            totalAppearances: player.careerStats.appearances,
            totalGoals: player.careerStats.goals,
            totalAssists: player.careerStats.assists,
            
            // Kulüp kariyeri
            clubsPlayed: player.careerHistory.clubs.length,
            longestStay: this.calculateLongestClubStay(player),
            mostSuccessfulClub: this.findMostSuccessfulClub(player),
            
            // Başarılar
            trophiesWon: player.trophies.length,
            individualAwards: player.individualAwards,
            
            // Rekorlar
            highestMarketValue: player.careerPeaks.marketValue,
            bestSeasonGoals: player.careerPeaks.goalsInSeason,
            bestMatchRating: player.careerPeaks.matchRating,
            
            // Milli takım
            nationalTeamCaps: player.nationalTeamStats.caps,
            nationalTeamGoals: player.nationalTeamStats.goals,
            majorTournaments: player.nationalTeamStats.tournaments
        };
    }
}
```