## initializeSDK
* appId - analytics web페이지의 설정 메뉴에서 확인할 수 있습니다. App마다 할당되는 고유 ID입니다.
* company Id - analytics web페이지의 설정 메뉴에서 확인할 수 있습니다. Company마다 할당되는 고유 ID입니다.
* appVersion - 현재 앱의 벼전입니다. 게임에서 임의로 정의하면 됩니다.
* useLoggingUserId - 사용자 구분 기준을 정합니다. true인 경우 게임에서 사용하는 user id기준, false인 경우 device id 기준입니다. 게임의 상황에 따라 결정하면 되지만 한번 정한 기준을 운영중에 변경하게 되면 지표에 문제가 생길 수 있습니다.

## setUserId
* userId - 앱에서 사용자를 구분하는 값입니다. userid, memberno, kakaono, facebookid등 게임 내에서 사용자를 구분할 수 있는 값을 사용하면 됩니다. initializeSDK에서 useLoggingUserId을 true로 설정했으면 반드시 입력해야 합니다. false로 설정한 경우에도 promotion이나 campaign을 사용하려면 역시 입력해야 합니다.
* useCampaignOrPromotion - 프로모션이나 캠페인을 사용하는 경우 true입니다.

## traceFriendCount
* friendCount - 현재 사용자의 친구 숫자 입니다. 일반적으로 소셜 그래프 로딩 완료 시점에 호출합니다.

## tracePurchase
* itemCode - In-App 구매시 해당 상품의 코드 입니다. 게임에서 정의합니다.
* payment - In-App 구매시 사용자가 지불한 금액입니다.
* unitCost - In-App 구매시 해당 상품의 가격입니다. 일반적으로 payment와 동일합니다.
* currency - 사용자가 결제한 통화 코드입니다. ISO_4217에 정의되어 있습니다.
* level - 구매한 시점에 사용자 레벨입니다.

[Store에서 가져온 상품 가격 정보를 tracePurhcase에서 사용하기](Store에서 가져온 상품 가격 정보를 tracePurhcase에서 사용하기) 참고


## traceMoneyAcquisition / traceMoneyConsumption
* usageCode - 개임내 재화에 대한 코드 입니다. 게임에서 정의합니다.
* type - "0","1"을 사용 가능합니다. "0"은 1차 재화, "1"은 2차 재화입니다.
* acquisitionAmount - 사용/획득한 개수입니다.
* level - 사용/획득한 시점에 사용자 레벨입니다.

## traceLevelUp
* level - 레벨업이 발생하는 시점에 사용자 레벨입니다. 사용자가 레벨업에 소요하는 시간을 측정하기 위한 값이기 때문에 이 값은 증가할때만 호출해야 합니다.

## traceEvent
* eventType - Custom Event Type입니다. 게임에서 정의합니다.
* eventCode - Custom Event Code입니다. 게임에서 정의합니다.
* param1 - Custom Event Parameter입니다. 게임에서 정의합니다.
* param2 - Custom Event Parameter입니다. 게임에서 정의합니다.
* value - 위에서 정의한 Type,Code,Param에 대한 값입니다.
* level - 이벤트가 발생한 시점에 사용자 레벨입니다.

## traceStartSpeed / traceEndSpeed
* intervalName - 시간을 측정할 구간에 대한 정의입니다. 게임에서 임의 값을 정하여 사용합니다. 동일한 intervalName으로 start-end를 하면 end를 호출하는 시점에 해당 구간에 소요한 시간을 측정합니다.