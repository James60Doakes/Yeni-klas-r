# Sistem 7: Takım ve Lig Sistemi

## Gerçek Takım ve Lig Yapısı

### Lig Hiyerarşisi (İngiltere Örneği)
```
Premier League (Tier 1):
- 20 takım
- Manchester United, Liverpool, Arsenal, Chelsea vb.
- Prestij: 95-100
- Ortalama maaş: £50,000-£300,000/hafta

Championship (Tier 2):
- 24 takım  
- Leeds United, Leicester City vb.
- Prestij: 70-85
- Ortalama maaş: £10,000-£80,000/hafta

League One (Tier 3):
- 24 takım
- Portsmouth, Sheffield Wednesday vb.
- Prestij: 50-70
- Ortalama maaş: £2,000-£15,000/hafta

League Two (Tier 4):
- 24 takım
- Yerel takımlar
- Prestij: 30-50
- Ortalama maaş: £500-£5,000/hafta
```

### Takım Özellikleri Sistemi
```javascript
class ClubSystem {
    generateClubProfile(clubName) {
        return {
            // Temel bilgiler
            name: clubName,
            founded: this.getFoundedYear(clubName),
            stadium: this.getStadiumInfo(clubName),
            colors: this.getClubColors(clubName),
            
            // Finansal durum
            budget: this.calculateBudget(clubName),
            transferBudget: this.calculateTransferBudget(clubName),
            wageBudget: this.calculateWageBudget(clubName),
            
            // Prestij ve hedefler
            prestige: this.calculatePrestige(clubName),
            expectations: this.setSeasonExpectations(clubName),
            
            // Takım kadrosu
            squad: this.generateSquad(clubName),
            formation: this.getPreferredFormation(clubName),
            playStyle: this.getPlayingStyle(clubName)
        };
    }
    
    calculatePrestige(clubName) {
        let factors = {
            historicalSuccess: this.getHistoricalTrophies(clubName),
            recentSuccess: this.getRecentPerformance(clubName),
            fanBase: this.getFanBaseSize(clubName),
            facilities: this.getFacilityQuality(clubName),
            financialPower: this.getFinancialStrength(clubName)
        };
        
        return this.weightedAverage(factors, {
            historicalSuccess: 0.3,
            recentSuccess: 0.25,
            fanBase: 0.2,
            facilities: 0.15,
            financialPower: 0.1
        });
    }
}
```

## Gerçek Oyuncu Veritabanı

### Oyuncu Profil Sistemi
```javascript
class RealPlayerDatabase {
    generatePlayerProfile(playerName, clubName) {
        let realPlayerData = this.getRealPlayerData(playerName);
        
        return {
            // Kişisel bilgiler
            name: playerName,
            age: realPlayerData.age,
            nationality: realPlayerData.nationality,
            height: realPlayerData.height,
            weight: realPlayerData.weight,
            preferredFoot: realPlayerData.preferredFoot,
            
            // Pozisyon bilgileri
            primaryPosition: realPlayerData.position,
            secondaryPositions: realPlayerData.alternativePositions,
            
            // İstatistikler (gerçek performansa dayalı)
            stats: this.convertRealStatsToGameStats(realPlayerData),
            potential: this.calculatePotential(realPlayerData),
            
            // Sözleşme bilgileri
            contract: {
                club: clubName,
                expiryDate: realPlayerData.contractExpiry,
                wage: this.estimateWage(realPlayerData),
                releaseClause: realPlayerData.releaseClause
            }
        };
    }
    
    convertRealStatsToGameStats(realData) {
        // Gerçek hayat performansını oyun istatistiklerine çevir
        return {
            pace: this.convertPaceRating(realData.speed),
            shooting: this.convertShootingRating(realData.goals, realData.shots),
            passing: this.convertPassingRating(realData.passAccuracy, realData.assists),
            dribbling: this.convertDribblingRating(realData.dribbles, realData.skills),
            defending: this.convertDefendingRating(realData.tackles, realData.interceptions),
            physical: this.convertPhysicalRating(realData.strength, realData.stamina)
        };
    }
}
```

## Sezon Yapısı ve Fikstür

### Sezon Takvimi
```
Ağustos:
- Sezon başlangıcı
- Transfer penceresinin kapanması
- İlk lig maçları

Eylül-Aralık:
- Düzenli lig maçları
- Kupa maçları başlangıcı
- Uluslararası maç araları

Ocak:
- Kış transfer penceresi
- Kupa maçları devam
- Lig maçları devam

Şubat-Mayıs:
- Sezon sonu yaklaşımı
- Kupa finalleri
- Şampiyonluk yarışı
- Küme düşme mücadelesi

Haziran-Temmuz:
- Sezon sonu
- Yaz transfer penceresi
- Oyuncu tatilleri
```

### Fikstür Sistemi
```javascript
class FixtureSystem {
    generateSeasonFixtures(league) {
        let teams = league.teams;
        let fixtures = [];
        
        // Çift devreli lig sistemi
        for (let round = 1; round <= (teams.length - 1) * 2; round++) {
            let roundFixtures = this.generateRoundFixtures(teams, round);
            fixtures.push({
                round: round,
                matches: roundFixtures,
                date: this.calculateMatchDate(round)
            });
        }
        
        return this.optimizeFixtures(fixtures);
    }
    
    generateRoundFixtures(teams, round) {
        let matches = [];
        let homeTeams = teams.slice(0, teams.length / 2);
        let awayTeams = teams.slice(teams.length / 2).reverse();
        
        // Round-robin algoritması
        for (let i = 0; i < homeTeams.length; i++) {
            matches.push({
                home: homeTeams[i],
                away: awayTeams[i],
                date: this.calculateMatchDate(round),
                importance: this.calculateMatchImportance(homeTeams[i], awayTeams[i])
            });
        }
        
        return matches;
    }
}
```

## Takım AI ve Taktik Sistemi

### Takım Taktikleri
```
Formasyonlar:
- 4-4-2: Dengeli, klasik
- 4-3-3: Hücum odaklı
- 3-5-2: Kanat ağırlıklı
- 4-2-3-1: Modern, esnek
- 5-3-2: Savunma odaklı

Oyun Stilleri:
- Tiki-Taka: Kısa pas, top kontrolü
- Counter-Attack: Hızlı kontra
- Long Ball: Uzun pas, fiziksel
- High Press: Yüksek baskı
- Park the Bus: Savunma bloku
```

### Takım AI Karar Verme
```javascript
class TeamAI {
    makeTeamDecisions(team, opponent, gameState) {
        let teamStrategy = this.analyzeTeamStrategy(team, opponent);
        let currentSituation = this.analyzeGameSituation(gameState);
        
        return {
            formation: this.selectFormation(teamStrategy, currentSituation),
            tactics: this.selectTactics(teamStrategy, currentSituation),
            substitutions: this.planSubstitutions(team, gameState),
            setPlayStrategy: this.planSetPlays(team, opponent)
        };
    }
    
    analyzeTeamStrategy(team, opponent) {
        let strengthComparison = this.compareTeamStrengths(team, opponent);
        let homeAdvantage = team.isHome ? 1.1 : 1.0;
        let managerStyle = team.manager.preferredStyle;
        
        return {
            approach: this.determineApproach(strengthComparison, homeAdvantage),
            focus: this.determineFocus(managerStyle, strengthComparison),
            riskLevel: this.calculateRiskLevel(team.currentPosition, team.objectives)
        };
    }
}
```

## Kulüp Yönetimi ve Gelişim

### Kulüp Altyapısı
```
Tesis Seviyeleri:
1. Temel Seviye:
   - Basit antrenman sahası
   - Küçük stadyum (5,000-15,000)
   - Sınırlı tıbbi destek

2. Orta Seviye:
   - Modern antrenman merkezi
   - Orta boy stadyum (15,000-40,000)
   - İyi tıbbi ve beslenme desteği

3. Elit Seviye:
   - Son teknoloji antrenman merkezi
   - Büyük stadyum (40,000+)
   - Tam tıbbi ve bilimsel destek
   - Gençlik akademisi

Tesis Etkisi:
- Oyuncu gelişimi: %+5 ile %+25
- Sakatlık riski: %-10 ile %-30
- Oyuncu morali: +5 ile +20 puan
- Transfer çekiciliği: +10 ile +50 puan
```

### Kulüp Finansal Sistemi
```javascript
class ClubFinances {
    calculateSeasonBudget(club) {
        let income = {
            ticketSales: this.calculateTicketRevenue(club),
            sponsorship: this.calculateSponsorshipDeals(club),
            tvRights: this.calculateTVRights(club.league),
            merchandising: this.calculateMerchandising(club),
            playerSales: club.transferIncome
        };
        
        let expenses = {
            playerWages: this.calculateTotalWages(club.squad),
            staffSalaries: this.calculateStaffCosts(club),
            facilities: this.calculateFacilityCosts(club),
            operations: this.calculateOperationalCosts(club)
        };
        
        return {
            totalIncome: Object.values(income).reduce((a, b) => a + b, 0),
            totalExpenses: Object.values(expenses).reduce((a, b) => a + b, 0),
            netProfit: income.total - expenses.total,
            availableBudget: this.calculateAvailableBudget(income, expenses)
        };
    }
}
```