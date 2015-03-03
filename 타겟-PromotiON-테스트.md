프로모션 테스트를 위해서는 인벤토리(내가 등록한 광고를 보여주는) 역할을 하는 앱-인벤토리 테스트 앱-이 필요합니다.
아직 프로모션 진행 전 상태이기 때문에 이 역할을 할 수 있는 앱을 별도로 제공하고 있습니다.
프로모션 등록 페이지에서 다운로드 받아서 설치한 후 테스트를 진행해야 합니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_target_1.png)

--
### 노출
인벤토리 테스트앱에서 내 앱의 AppKey를 입력하고 "프로모션 실행"을 누르면 프로모션 보드가 뜹니다.
여기에 등록한 프로모션이 정상적을 노출되면 "노출" 단계 테스트가 완료됩니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_target_2.png)

--

### 실행
프로모션 보드에서 "게임하기" 버튼을 누르면 게임이 설치되지 않은 경우 google play store의 해당 게임 페이지로 이동합니다.
설치된 경우는 게임을 실행합니다. (지금은 게임에 프로모션 적용중인 상태이니 보통은 설치되어 있는 상태입니다.)
"게임하기" 버튼을 누르면 "실행" 단계 테스트가 완료됩니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_target_3.png)

--

### 미션, 보상
실행 단계에서 "게임하기" 버튼을 눌러 게임을 실행한 경우 게임의 CampaignListener를 통해서 OnMissionComplete callback을 받습니다.
인벤토리인 경우는 "*click|1" 이 값이 오는 반면 타겟 게임의 설치 보상인 경우는 "*install|1" 값이 옵니다.
이후 절차는 인벤토리 보상 테스트와 동일합니다.

설치 미션이 아닌 게임에서 임의로 만든 미션인 경우, 예를들어 특정 레벨 달성이 미션인 경우, 해당 레벨을 달성하는 시점에 게임 서버에서 프로모션 서버로 check-mission을 하면 역시 위와 동일하게 보상 정보를 게임서버로 return 합니다. 이후 보상지급 및 클라 UI 처리는 게임에서 적절히 하면 됩니다.

즉 설치미션인 경우 SDK callback (Key:*install, Value:1)을 게임 클라이언트가 받아서 보상관련 처리가 시작되고, Custom Mission인 경우 게임쪽에서 정의한 Key, Value를 가지고 게임에서 보상 지급 프로세스를 시작합니다.

check-mission을 요청하여 정상적으로 보상 응답을 받으면 미션/보상 단계가 완료됩니다.

![image](https://raw.githubusercontent.com/ToastAnalytics/ToastAnalytics/master/wiki_images/test_target_4.png)
