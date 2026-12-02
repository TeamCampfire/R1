# Campfire

Unreal Engine과 C++로 만든 1인칭 생존 크래프팅 멀티플레이 게임입니다. Rust를 참고했습니다. 같은 LAN에 있는 1~4명이 한 방에서 자원을 모으고, 도구와 거점을 만들고, 허기와 갈증을 관리하며 함께 살아남습니다. 서로 협력할 수도, 다른 플레이어를 약탈할 수도 있습니다.

언리얼 10기 팀 프로젝트로, 프로그래머 5명이 2026년 8월 24일부터 9월 14일까지 만들었습니다.

자세한 플레이 방법은 [사용자 매뉴얼](https://docs.google.com/document/d/1jshYvj72cm3RrlZUDeY9xTVEFqpR1quE/edit)에 있습니다.

## 실행 방법

1. Unreal Engine 5.8과 Visual Studio 2022(C++를 사용한 게임 개발 워크로드)를 설치합니다.
2. `R1.uproject`를 열고 C++ 모듈 빌드를 진행합니다.
3. 시작 맵은 `Lv_MainMenu`입니다.

멀티플레이는 LAN 리슨 서버 방식입니다(Online Subsystem Null).

- 방 만들기: 왼쪽 HOST SERVER 패널에서 방 이름과 최대 인원(1~4명)을 정하고 HOST SERVER를 누릅니다. 방이 만들어지면 자동으로 입장합니다.
- 방 참가: 방 목록에서 방을 고르고 JOIN SERVER를 누릅니다. 목록은 REFRESH로 다시 불러옵니다. 게임 중에도 인원이 남아 있으면 참가할 수 있습니다.
- 호스트가 방을 닫으면 모든 게스트의 연결도 끊깁니다.

에디터에서 여러 명을 테스트하려면 Play 옵션에서 Net Mode를 Play As Listen Server로 두고 플레이어 수를 늘리면 됩니다.

## 조작

키는 게임 메뉴(Esc)의 Option에서 바꿀 수 있고, 바꾼 키는 다음 실행에도 유지됩니다.

| 입력 | 기능 |
|---|---|
| W A S D | 이동 |
| 마우스 | 시점 조절 |
| Space | 점프 |
| 왼쪽 Shift | 달리기 |
| 왼쪽 Ctrl | 앉기 |
| E | 상호작용(줍기, 시설, 창고, 시체, 차량 탑승과 하차) |
| 마우스 왼쪽 | 주 액션(공격, 도구 사용, 설치) |
| 마우스 오른쪽 | 보조 액션(낚시 조준, 건축 메뉴 등) |
| 1 ~ 6 | 벨트 슬롯 아이템 장착 또는 사용 |
| Tab | 인벤토리 |
| Q | 개인 제작 |
| T / Enter | 채팅 열기 / 보내기 |
| Esc | 게임 메뉴 |

낚시는 우클릭으로 수면을 조준하고 좌클릭으로 찌를 던집니다. 입질이 오면 좌클릭으로 챔질하고, A/D로 물고기와 반대 방향으로 버티며 S나 좌클릭으로 릴을 감습니다. Space로 취소합니다. 차량은 W/S로 가속과 제동, A/D로 조향합니다.

## 주요 기능

### 채집

- 나무와 돌은 도끼와 곡괭이로 쳐서 얻습니다. 표면의 빨간 X(스위트 스팟)를 맞히면 피해와 획득량이 2배가 되고, X는 근처로 옮겨 갑니다.
- 대마풀은 E로 바로 줍고, 드럼통은 부수면 고철과 금속 조각이 바닥에 떨어집니다.
- 사슴을 사냥한 뒤 시체를 채집하면 생고기와 가죽이 나옵니다.
- 자원은 스포너가 정해진 구역 안에 일정 수만큼 배치합니다. 물 위에는 생기지 않고, 다 캔 자원은 시간이 지나면 다른 위치에서 다시 나타납니다.

### 생존

- 체력, 수분, 칼로리를 관리합니다. 수분이 50 이하면 달리기가 제한되고, 25 이하면 체력이 계속 줄어듭니다. 칼로리는 100 이하에서 배고픔, 40 이하에서 체력이 계속 줄어듭니다.
- 음식과 물병으로 회복하고, 붕대와 회복 물약으로 체력을 채웁니다.
- 죽으면 인벤토리가 시체에 남고, 다른 플레이어가 시체에서 아이템을 가져갈 수 있습니다. 침낭을 설치해 두면 그 위치에서 부활합니다.

### 제작과 모닥불

- Q로 여는 개인 제작창과 작업대 제작창이 있습니다. 주문하면 재료가 먼저 빠지고 대기열 순서대로 만들어지며, 취소하면 미완성분의 재료가 돌아옵니다.
- 모닥불에 연료와 생고기나 생선을 넣고 불을 켜면 요리가 되고, 연료가 다 타면 숯이 나옵니다.

### 건축

- 건축 도면을 들고 우클릭하면 방사형 메뉴에서 토대, 벽, 반벽, 문틀 벽, 창문 벽, 지붕, 계단을 고릅니다.
- 설치 전 프리뷰가 설치 가능하면 파란색, 불가능하면 빨간색으로 보입니다. 벽과 지붕은 기존 건축물의 스냅 지점에 맞춰 붙습니다.
- 건축용 망치로 치면 연결된 건물 전체의 내구도가 줄고, 0이 되면 철거되면서 재료가 바닥에 떨어집니다.

### 도구, 탈것, 환경

- 도구는 벨트 슬롯에 놓고 숫자키로 듭니다. 도구마다 애니메이션 레이어가 따로 있고, 본인 화면에는 1인칭 팔이, 다른 사람 화면에는 전신이 보입니다.
- 자동차에 E로 타면 운전석은 운전, 나머지 좌석은 승객이 됩니다. 말도 탈 수 있습니다.
- 낮과 밤이 서버 시간에 맞춰 바뀌고, 밤에는 횃불과 모닥불로 시야를 확보합니다.
- 창고, 작업대, 모닥불, 건축물, 시체는 모든 플레이어가 같은 상태로 공유합니다. 인벤토리와 개인 제작 대기열은 플레이어마다 따로 관리됩니다.

## 폴더 구조

`Source/R1`의 `Public`과 `Private`는 같은 구조로 나뉩니다.

| 폴더 | 내용 |
|---|---|
| `Character` | 플레이어, 플레이어 컨트롤러, 애니메이션 인스턴스, 동물(`Animal`) |
| `Component` | 플레이어와 액터에 붙는 기능 컴포넌트(스탯, 인벤토리, 도구, 채집, 제작, 건축 배치 등) |
| `Item` | 손에 드는 도구(`HeldItem`), 설치물(`PlaceableItem`), 줍는 아이템과 식물 |
| `Data` | 아이템, 건축 파츠, 레시피, 모닥불 설정 데이터 에셋 |
| `BuildingSystem` | 건축물 액터와 배치 미리보기 |
| `Vehicle` | 자동차, 말 |
| `Spawner`, `Subsystem` | 자원 스포너, 픽업 풀 |
| `Multiplayer` | 세션 생성, 검색, 참가 |
| `Environment` | 낮과 밤 |
| `Interface` | 상호작용, 체력, 채집, 탈것 인터페이스 |
| `Widget` | 모든 UI |

## 클래스 구조

### 상속 관계

```
AActor
├── AHeldItemBase               손에 드는 도구 (3인칭·1인칭 메시를 함께 가짐)
│   ├── AFishingRod
│   ├── ATorch
│   ├── ABuildingHammer
│   ├── ABuildingPlan
│   ├── AWaterBottle
│   └── ABandage
├── APlaceableItemBase          설치형 아이템
│   ├── ACampfire
│   ├── AWorkbench
│   ├── AWarehouseBase
│   └── ASleepingBag
├── ABuildingActor              설치된 건축물
├── ABuildingPreviewActor       건축 미리보기
├── AItemPickup                 바닥에 떨어진 아이템
├── AHemp                       대마풀
├── AFishingBobber              낚시찌
├── AHarvestSpawner             자원 스포너
└── ADayNightCycle              낮과 밤

ACharacter
├── AActionCharacter            플레이어
├── AAnimalCharacter            사슴
└── AHorse                      말

AWheeledVehiclePawn
└── AWheeledVehicleBase         자동차 (Chaos Vehicles)

UPrimaryDataAsset
├── UItemDataBase               아이템 공통 데이터
│   ├── UHeldItemData
│   ├── UConsumableItemData
│   ├── UEquipmentItemData
│   └── UPlaceableItemData
├── UBuildingPartDefinition     건축 파츠
└── UCampfireConfigDataAsset    모닥불 설정
```

### 플레이어

플레이어 기능은 컴포넌트로 나눠 `AActionCharacter`에 붙였습니다. 캐릭터는 다른 사람에게 보이는 3인칭 전신 메시와, 카메라에 붙어 본인에게만 보이는 1인칭 팔 메시를 함께 가집니다.

| 컴포넌트 | 역할 |
|---|---|
| `UStatComponent` | 체력, 수분, 칼로리, 체온, 상태 이상 |
| `UInventoryComponent` | 메인 인벤토리, 장비, 벨트 슬롯 |
| `UHeldItemComponent` | 손에 든 도구 장착과 입력 전달, 도구별 애니메이션 레이어 연결 |
| `UInteractionComponent` | 바라보는 상호작용 대상 탐지와 하이라이트 |
| `UWarehouseInventoryComponent` | 창고 열기와 아이템 이동 |

### 그 밖의 주요 클래스

| 클래스 | 종류 | 역할 |
|---|---|---|
| `UHarvestableComponent` | 컴포넌트 | 채집 대상이 되게 함. 피해와 획득량 계산, 스위트 스팟 |
| `UBuildingPlacementComponent` | 컴포넌트 | 건축 메뉴, 미리보기, 스냅, 설치 |
| `UCraftingComponent` | 컴포넌트 | 개인 제작과 작업대 제작 대기열 |
| `UCampfireComponent` | 컴포넌트 | 모닥불 연료와 요리 |
| `UItemPickupPoolSubsystem` | 월드 서브시스템 | 바닥에 떨어지는 아이템을 풀로 관리 |
| `UMultiplayerSessionSubsystem` | 게임 인스턴스 서브시스템 | 세션 생성, 검색, 참가, 종료 |
| `UHorseMovementComponent` | 무브먼트 컴포넌트 | 말 이동 |

### 인터페이스

| 인터페이스 | 구현하는 곳 | 용도 |
|---|---|---|
| `IInteractableInterface` | 플레이어(시체), 픽업, 대마풀, 시설, 창고 | E 키 상호작용 |
| `IHarvestable` | `UHarvestableComponent` | 도구로 쳤을 때 채집 처리 |
| `IHarvestPoolable` | 사슴, 대마풀, 픽업 | 스포너 풀에서 꺼내고 돌려놓을 때 상태 초기화 |
| `IVehicleInterface` | 자동차, 말 | 탑승과 하차 |
| `IRespawnPointInterface` | 침낭 | 부활 위치 |

### 멀티플레이

세션은 `UMultiplayerSessionSubsystem`이 만들고, 찾고, 참가하고, 정리합니다. 게임 안에서는 다음 규칙을 따릅니다.

- 액터의 생성과 파괴, 결과를 바꾸는 계산은 서버에서 합니다. 클라이언트는 Server RPC로 요청하고 결과를 복제로 받습니다.
- 모두에게 보여야 하는 연출(타격 이펙트, 몽타주)은 Multicast로 보냅니다. 행동한 본인은 먼저 재생하고, Multicast에서는 건너뜁니다.
- 리슨 서버의 호스트에게는 `OnRep`이 자동으로 불리지 않아서, 서버에서 값을 바꾼 뒤 직접 호출합니다.
- 인벤토리 슬롯처럼 본인만 알면 되는 값은 `COND_OwnerOnly`로, 조작하는 본인이 이미 아는 값은 `COND_SkipOwner`로 복제합니다.

## 팀

| 이름 | 맡은 일 | 주요 클래스 |
|---|---|---|
| 주형진 (팀장) | 자원 채집과 스위트 스팟, 도구 장착과 공격, 1인칭 시점, 자원 스포너와 오브젝트 풀, 동물과 사냥, 낚시, 횃불 | `UHarvestableComponent`, `AHarvestSpawner`, `UItemPickupPoolSubsystem`, `UHeldItemComponent`, `AFishingRod`, `AAnimalCharacter` |
| 강진구 | 생존 상태, 사망과 리스폰, 침낭 부활, 차량과 말 | `UStatComponent`, `AWheeledVehicleBase`, `AHorse` |
| 우진 | 건축 시스템, 텍스트 채팅, 낮과 밤 | `UBuildingPlacementComponent`, `ABuildingActor`, `ADayNightCycle`, `UChatWidget` |
| 전선현 | LAN 멀티플레이 세션, 개인 제작과 작업대 제작, 모닥불, 시체 파밍 | `UMultiplayerSessionSubsystem`, `UCraftingComponent`, `UCampfireComponent` |
| 최요환 | 캐릭터 기본 이동과 애니메이션, 아이템 데이터, 인벤토리와 벨트, 상호작용과 하이라이트, 창고, 소비 아이템 효과, 환경설정과 키 변경, 픽업 알림 | `UInventoryComponent`, `UInteractionComponent`, `UItemDataBase`, `UOptionsControlsWidget` |

이 프로젝트는 Rust에서 추출한 일부 리소스를 비상업적 학습용으로 사용했습니다. 외부 배포와 상업적 이용을 목적으로 하지 않습니다.
