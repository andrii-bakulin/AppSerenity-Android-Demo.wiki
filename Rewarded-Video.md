## WARNING!

All methods require to execute from `main thread`

## Check is Rewarded Video ready
```
    bool isReady = AdRewardedVideo.isReady();
```

## Show Rewarded Video with callback call
```
    bool isStartPlaying = AdRewardedVideo.playVideo(new AdRewardedVideoListener() {
        @Override
        public void onRewardedVideoAdClosed(AdNetwork adNetwork, RewardedVideoFinishState finishState, int reward, String currency) {
            if( finishState == RewardedVideoFinishState.COMPLETED )
            { /* Do Reward */ }
            else
            { /* Ignore Reward */ }
        }
    });
```
*Warning*
Not all networks return `reward` & `currency` values, so it just for fun :)

RewardedVideoFinishState has 3 states:
```
    COMPLETED - user successfully completes watching a video. Require to reward user!
    SKIPPED - user skipped ad (supported for example by Admob). No need to reward user!
    ERROR - something went wrong. No need to reward user!
```
