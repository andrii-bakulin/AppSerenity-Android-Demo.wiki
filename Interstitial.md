## Check Interstitial banner is ready
```
    bool isReady = AdInterstitial.isReady();
```

## Show Interstitial banner
```
    booo isShowed = AdInterstitial.showAd();
```
if in some cases AppSerenity cannot show banner, for example, if it not ready on-call `.showAd()`, the method will return `FALSE`
