initializeSDK를 호출하면 SDK 내부적으로 서버에 요청하여 프로모션에 필요한 정보를 받아옵니다.
Logcat에 아래와 같은 로그가 있으면 정상적으로 프로모션 정보를 받아온 상태입니다.

    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Custom Key : *click
    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Custom Val : 1
    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Button Image URL : https://api-storage.cloud.toast.com/v1/AUTH_777b4db6b7dd469cbae6c7bb0fb70eee/promotion_web/pro351c2b63571fc2e48e79d573e18b2388513
    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Promotion Page URL : https://promotion-analytics.cloud.toast.com
    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Promotion ID : 481
    02-11 10:50:36.666: D/Analytics:ToastPromotion(18738): Button Image Exist : /data/data/com.nhnent.neaflat.sample/cache/2015674419

이 로그 이후에 isPromotionAvailable()을 호출하면 true를 반환 합니다.
이 로그가 보이지 않고 false를 반환한다면 아래 항목들에 대한 확인이 필요합니다.

--

### 테스트 디바이스를 등록해야 합니다.
initializeSDK에서 useLoggingUserId를 true로 한 경우는 UserID를, false로 한 경우에는 DeviceID를 테스트 디바이스에 등록해야 합니다.
테스트 디바이스 등록은 앱 설정 페이지에서 합니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/isPromotion_1.png)

--

### 테스트 시작 상태인지 확인합니다.
버튼이 "테스트 시작하기"상태면 클릭하여 상태를 "결과보기"로 변경해야 합니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/isPromotion_2.png)

--

### 디바이스의 구글 설정에서 "관심기반 광고 선택 해제"가 체크되어있는지 확인합니다.
해당 항목이 체크되어 있으면 프로모션 기능을 사용하지 않습니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/isPromotion_3.png)