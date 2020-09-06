## Show banners
When need starts show banner call:
```
    AdBanner.startRequestAndShowBanner();
```
after that AppSerenity will start to make requests for ad-networks for banners. When the banner will be ready, then it'll be shown at activity (on top).

## Stop showing banners
When need stops show banner call:
```
    AdBanner.stopRequestsAndHideBanner();
```

## Detect banner height
If you need detect banner height (in pixels) call:
```
    int bannerHeightPx = AdBanner.getBannerHeightPx(AdBanner.detectBestBannerSize());
```
if AppSerenity failed to detect banner height -> then will return 0 as a result.
