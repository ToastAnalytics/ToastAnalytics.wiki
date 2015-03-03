### 노출
SDK에서 isPromotionAvailable()을 호출하여 true를 응답으로 받으면 "노출" 단계 테스트가 완료됩니다.
isPromotionAvailable()이 false인 경우는 [여기](isPromotionAvailable() 함수의 결과가 False인 경우 확인항목) 에서 설명하는 항목들을 확인합니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_inventory_1.png)

--

### 실행
isPromotionAvailable()의 return을 true로 받으면 게임에서는 프로모션 진입 버튼을 생성합니다.
이 버튼을 누르면 launchPromotion()을 호출하여 프로모션 보드가 있는 웹뷰가 열립니다.
이 웹뷰가 보이면 "실행"단계 테스트가 완료됩니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_inventory_2.png)

--

### 보상
클라이언트에서 CampaignListener를 등록한 경우(setCampaignListener를 이용하여 등록합니다) 프로모션 웹뷰가 열릴때 OnMissionComplete callback을 받습니다. 
이때 받은 값(현재는 "*click|1"입니다)을 게임서버로 전달하고 게임 서버에서는 이 값을 다시 프로모션 서버로 전달하여 정상적으로 보상 응답을 받게 되면 보상 단계가 완료됩니다.
보상 응답은 하루에 한번(한국시간 오전 9시 기준 Reset)만 받을 수 있습니다. 
테스트를 위해서 다시 보상을 받고 싶은 경우에는 인벤토리를 '수정'-'저장'하여 노출단계부터 다시 테스트를 진행하면 됩니다.

게임서버에서 프로모션 서버로 보내는 요청-응답은 아래와 같은 형태입니다. (rewarsList에 값이 있는 경우 보상을 받은 상태입니다)

* Request Server : https://api-campaign-analytics.cloud.toast.com/campaign/v1/server/check-mission
* Resuest Body : {"header":{"transactionId" : 1419384276639}, "userId": "USER_ID", "appId": "APP_KEY", "missionKey": "*click", "missionValue": 1}
* Response Body : { "header": { "isSuccessful": "true", "resultCode": 0, "resultMessages": [ "Work Success" ], "serviceCode": 196611, "transactionId": 1419384276639 }, "rewardList": [ { "campaignId": 500, "promoDateBegin": "2014-12-23 05:42:51.000", "promoDateEnd": "2099-12-31 23:59:59.000", "rewardCode": "REWARD", "rewardDateBegin": "2014-12-23 05:42:51.000", "rewardDateEnd": "2099-12-31 23:59:59.000", "rewardValue": 1 } ] }

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_inventory_3.png)