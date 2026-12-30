# 좀비 멀티플레이

책 『레트로의 유니티 게임 프로그래밍 에센스』(이제민)의 좀비 멀티플레이 예제([Unity-Programming-Essence](https://github.com/IJEMIN/Unity-Programming-Essence))를 바꾼 프로젝트입니다.
2022년 12월에 Unity 2021.3.15f1로 작업했습니다(README 수정 2023년 4월).

## 직접 바꾼 것

스크립트는 [Assets/Scripts](Assets/Scripts)에 있습니다.

- 회전하며 움직이던 조작을 WASD로 상하좌우 자유 이동하게 바꿨습니다(`PlayerInput.cs`, `PlayerMovement.cs`).
- 캐릭터가 마우스 위치를 바라보게 했습니다(`PlayerLookAtMouse.cs` 새로 작성). 카메라에서 바닥 평면으로 레이를 쏴 방향을 구합니다.
- 총알이 마우스 위치로 나가게 바꿨습니다(`Gun.cs`). 조준 지점은 빨간 공으로 표시합니다.
- 조작법을 알려 주는 첫 화면과 종료 버튼을 추가했습니다(`Gameuse.cs`, `GameOutButton.cs`).
- 난이도를 낮추려고 아이템이 더 자주 나오게 했습니다.

## 화면

조작법을 알려 주는 첫 화면입니다.

![조작법 화면](https://user-images.githubusercontent.com/63357336/209616695-52add304-fab7-40a8-9071-803cfb8ede3e.png)

서버를 찾아 멀티플레이를 시작하는 화면입니다.

![서버를 찾아 멀티플레이를 시작하는 화면](https://user-images.githubusercontent.com/63357336/209616701-36338fe9-2878-49ef-8828-f115fa0577f5.png)

게임 장면 1입니다.

![게임 장면 1](https://user-images.githubusercontent.com/63357336/209616702-a5f529c7-6f0c-4651-b3fc-6889bbecfe7a.png)

게임 장면 2입니다.

![게임 장면 2](https://user-images.githubusercontent.com/63357336/209616705-98f810d2-7e89-4dbb-bc45-aa92d6f0493d.png)

## 여는 법

재배포할 수 없는 에셋을 뺐기 때문에 그대로 열면 컴파일 오류가 납니다.

1. Unity 2021.3.15f1로 엽니다. 컴파일 오류 안내가 나오면 무시하고 엽니다.
2. Asset Store에서 `PUN 2 - FREE`와 Blink의 `Animations Starter Pack`을 받아 가져옵니다.
3. Photon 대시보드에서 앱을 만들고 `PhotonServerSettings`에 자기 App ID를 넣습니다.
4. `Assets/Scenes/GameUse Lobby` 장면을 실행합니다.

다시 받은 에셋으로 실행해 보지는 않았습니다.

## 뺀 에셋

재배포할 수 없는 에셋은 저장소에서 뺐습니다.

| 에셋 | 용도 | 비고 |
| --- | --- | --- |
| Photon PUN 2 | 네트워크 | 필수입니다. |
| Blink의 Animations Starter Pack | 이동 애니메이션 5개 | Asset Store에서 받아 가져옵니다. |
| Hierarchy 2 | 에디터 도구 | 없어도 됩니다. |
| 종료 버튼 아이콘 그림 | 종료 버튼 아이콘 | - |

원본 예제와 에셋은 저자가 제약 없이 쓸 수 있다고 적어 두었습니다(유니티짱 에셋 제외, 이 프로젝트에는 유니티짱이 없습니다).
레벨 3D 모델은 Kenney와 Quaternius의 CC0 모델입니다.
