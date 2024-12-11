# Better Bettor Final Report
## 1. Final Artifact Links
### 1.1 [Final Abstract](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Project-Abstract)
### 1.2 [Final Poster](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/betterBettorPoster.jpg)
### 1.3 [Lightning Talk](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/lightning-talk/BetterBettorLightningSlides.pptx)
### 1.4 [Project Management](https://github.com/orgs/CSC4790-Fall2024-Org/projects/19)
### 1.5 [Final Demo Video](https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/onedrive.aspx?e=5%3A2f44cf6a3af14a80bb704613cf43b390&sharingv2=true&fromShare=true&at=9&CT=1733774937331&OR=OWA%2DNT%2DMail&CID=b54a5bf8%2Dde38%2D04eb%2D3621%2D42462c36bcba&id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2024%20Senior%20Projects%2F13%2DBetterBettor&FolderCTID=0x012000B70BE31F53831540A470AE4DBB616FA0&view=0)

## 2. Requirements
### 2.1 Key User Stories 

| User Story | Status |
|------------|--------|
| As an advanced sports bettor, I want to be able to find positive expected value sports bets that are accurately devigged to the market average. (Shallow Trench) 6pts | Completed |
| As a sports bettor, I want to be able to view the odds from numerous different sportsbooks and see which one offers the best price. (Shallow Trench) 5pts | Completed |
| As a long-term bettor, I would like to keep track of my bets in an organized and clean format, totaling how much I have won/lost so far.  5pts | Deferred |
| As someone who is not confident in making decisions, I would like to follow the bets on this web page because they generally have a statistical advantage. 4pts | Completed |
| As a beginner sports bettor, I would like to learn about new strategies and concepts through the education section on the web page. 3pts | Completed |

### 2.2 [Stakeholder Interview](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Stakeholder-Interview)

## 3. Scope Adjustments 
### 3.1 [Scope Adjustments](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Scope-Adjustments)

## 4.Risks
### 4.1 [Risk Identification and Mitigation](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Risk-Identification-and-Mitigation)

## 5. Design
### 5.1 [Design Narrative](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Design-Narrative)
### 5.2 [Design Diagram](link to design diagram here)

## 6. Implementation
### 6.1 [Development Environment](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Development-Environment)
### 6.2 [Implementation Challenges](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Implementation-Challenges)
### 6.3 Code Samples
'''
const findMatchingOdd = (odds, targetName, market) => {
    if (market.toLowerCase().includes('moneyline')) {
        return odds?.find(odd => {
            const targetTeam = targetName.toLowerCase().replace(/\s+/g, '');
            const oddTeam = odd.name.toLowerCase().replace(/\s+/g, '');
            return targetTeam === oddTeam;
        });
    }
    return odds?.find(odd => odd.name === targetName);
};
'''
@csrf_exempt
def get_odds(request):
    cached_data = cache.get("odds_data")
    if cached_data:
        return JsonResponse(cached_data)

    odds_data = fetch_sportsbook_data()
    cache.set("odds_data", odds_data, timeout=3600)  # Cache for 1 hour
    return JsonResponse(odds_data)

@csrf_exempt
def refresh_odds(request):
    odds_data = fetch_sportsbook_data()
    cache.set("odds_data", odds_data, timeout=3600)
    return JsonResponse(odds_data)
'''

### 6.4 [User Interface](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/User-Interface-Examples)

## 7. Testing
### 7.1 [Test Scenarios](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Test-Cases)
### 7.2 [Alpha Test Results](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Alpha-Tester-Comments)
### 7.3 [Known Issues](Link to known issues)

## 8. Future Plans
### 8.1 [Future Plans](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Future-Plans)

## 9. [Project Retrospective](https://github.com/CSC4790-Fall2024-Org/Sports-Betting-Tool/wiki/Project-Retrospective)
