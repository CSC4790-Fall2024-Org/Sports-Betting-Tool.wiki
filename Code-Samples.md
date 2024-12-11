Code to use string matching for team names
```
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
```