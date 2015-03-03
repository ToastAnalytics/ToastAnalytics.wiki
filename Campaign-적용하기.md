**자세한 내용은 공식 가이드 문서(http://cloud.toast.com/documents/2/?content_id=45) 를 참고하세요.**

### 환경설정 

캠페인 적용을 위해서 가장 먼저 Analytics 웹페이지에서 캠페인을 생성해야 합니다.
http://analytics.toast.com/promotion/templatelist?appcode=YOUR_APP_CODE 에서 생성할 수 있습니다.

자세한 방법은 캠페인 가이드 문서를 참고하세요.

--

### 클라이언트 작업

> 클라이언트 작업은 기본 연동이 이후부터 설명합니다.

기본 연동이 완료되고 캠페인을 정상적으로 생성한 상태라면 아래와 같은 로그가 Console에 출력됩니다.
(등록된 캠페인이 여러개라면 캠페인 갯수만큼 로그가 출력됩니다.)

    02-11 12:19:15.516: D/Analytics:PromotionUIBuilder(5113): adspace : CAMPAIGN_SPACE promotion_id : 608


"CAMPAIGN_SPACE"라는 영역에 노출할 캠페인이 등록되어 있다는 의미입니다.
게임에서는 적절한 시점에 아래 코드를 호출하면 등록한 캠페인이 노출됩니다.
showCampaign/hideCampaing은 게임에서 다양한 방법으로 사용할 수 있도록 몇가지 API를 제공하고 있습니다.
자세한 내용은 Programmer Guide 문서를 참고하세요.

    GameAnalytics.showCampaign("CAMPAIGN_SPACE")

자세한 구현은 [Unity Sample Code](https://github.com/ToastAnalytics/ToastAnalytics/tree/master/SampleCode/Unity)를 참고하세요


프로모션 이미지가 노출되면서 아래와 같은 로그가 남습니다. (해당 사용자에게 프로모션 이미지가 노출되었다는 정보를 서버로 전송한 로그)

    02-09 15:09:38.266: D/Analytics:PromotionManager(20929): campaignOrPromotionId:602 / isCampaignId:false / txnId:4
    02-09 15:09:38.266: D/Analytics:PromotionManager(20929): Notify Campaign Server : https://api-campaign-analytics.cloud.toast.com/promotion/v3/client/execute_promotion
    02-09 15:09:38.276: D/Analytics:PromotionManager(20929): execute_promotion 
    02-09 15:09:38.276: D/Analytics:PromotionManager(20929): {"os":"aos","promoId":602,"campaignId":0,"appId":"51bb03803a76daef79fce61cd73de826fe94f1e6c432698c4a4ee2d6e6795191","loggingUserId":"SampleUser3","userId":"SampleUser3","countryCode":"KR","header":{"transactionId":4},"deviceId":"7f738f63-1636-4d15-81f7-9f3ab43040cb"}
    02-09 15:09:38.366: D/Analytics:PromotionManager(20929): execute_promotion success 602 { "header": { "isSuccessful": "true", "resultCode": 0, "resultMessages": [ "Work Success" ], "serviceCode": 196611, "transactionId": 4 } }

--

### 서버 작업

등록한 미션을 달성하면 check-mission을 호출한다.

    Promotion Server : https://api-campaign-analytics.cloud.toast.com/campaign/v1/server/check-mission
    check-mission data : {"header":{"transactionId" : 1423462586929}, "userId": "SampleUser3", "appId": "51bb03803a76daef79fce61cd73de826fe94f1e6c432698c4a4ee2d6e6795191", "missionKey": "TEST_MISSION_KEY", "missionValue": 10}


정상적으로 처리되면 아래와 같은 응답을 받는다.

    Http Request Success : [200] { "header": { "isSuccessful": "true", "resultCode": 0, "resultMessages": [ "Work Success" ], "serviceCode": 196611, "transactionId": 1423462586929 }, "rewardList": [ { "campaignId": 647, "promoDateBegin": "2015-02-09 02:00:00.000", "promoDateEnd": "2015-02-28 02:00:00.000", "rewardCode": "TEST_CAMPAIGN_REWARD", "rewardDateBegin": "2015-02-09 02:00:00.000", "rewardDateEnd": "2015-02-27 02:00:00.000", "rewardValue": 10 } ] }


게임 서버에서 필요한 작업은 [캠페인 가이드](http://cloud.toast.com/documents/2/?content_id=45#m3)를 참고하세요