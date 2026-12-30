# 유니티 연습 모음

유니티 예제를 공부하며 조작을 바꾸거나 코드를 정리한 저장소입니다.
따로 있던 저장소 두 개를 합치면서 재배포할 수 없는 에셋을 이전 커밋에서도 뺐습니다.

## 프로젝트

| 폴더 | 내용 | 유니티 버전 | 기간 |
| --- | --- | --- | --- |
| [Zombie-Multiplayer](Zombie-Multiplayer/) | 『레트로의 유니티 게임 프로그래밍 에센스』 좀비 멀티플레이 예제를 수정했습니다. | 2021.3.15f1 | 2022.12 (README 수정 2023.04) |
| [Design-Patterns](Design-Patterns/) | `unity-design-patterns` 예제를 분류하고 한국어 주석을 달며 일부 고쳤습니다. | 2022.3.22f1 | 2024.03 ~ 2024.06 |

## 좀비 게임에서 직접 바꾼 것

- [Zombie-Multiplayer/Assets/Scripts](Zombie-Multiplayer/Assets/Scripts)에서 회전 이동 조작을 WASD 상하좌우 자유 이동으로 바꿨습니다(`PlayerInput.cs`, `PlayerMovement.cs`).
- 카메라에서 바닥 평면으로 레이를 쏴 캐릭터가 마우스 위치를 바라보게 했습니다(`PlayerLookAtMouse.cs` 새로 작성).
- 총알이 마우스 위치로 나가게 바꾸고 조준 지점을 빨간 공으로 표시했습니다(`Gun.cs`).
- 조작법을 알려 주는 첫 화면과 종료 버튼을 추가했습니다(`Gameuse.cs`, `GameOutButton.cs`).
- 난이도를 낮추려고 아이템이 더 자주 나오게 했습니다.

## 디자인 패턴

직접 처음부터 만든 프로젝트가 아닙니다.
`unity-design-patterns` 예제를 가져와 생성, 구조, 행위 세 분류로 폴더를 정리하고 주석을 한국어로 옮기며 일부를 고쳤습니다.

| 분류 | 패턴 폴더 | 직접 한 일 |
| --- | --- | --- |
| 생성 | [abstract factory](Design-Patterns/Assets/생성%28Creational%29%20패턴/abstract%20factory) | - |
| 생성 | [builder](Design-Patterns/Assets/생성%28Creational%29%20패턴/builder) | - |
| 생성 | [factory method](Design-Patterns/Assets/생성%28Creational%29%20패턴/factory%20method) | 설명을 한국어로 옮겼습니다. |
| 생성 | [singleton](Design-Patterns/Assets/생성%28Creational%29%20패턴/singleton) | 코드를 수정하고 한국어 주석을 달았습니다(`Singleton.cs`, `GameManager.cs`, `ManagerSpawner.cs`). |
| 구조 | [decorator](Design-Patterns/Assets/구조%28Structural%29%20패턴/decorator) | - |
| 구조 | [flyweight pattern](Design-Patterns/Assets/구조%28Structural%29%20패턴/flyweight%20pattern) | - |
| 행위 | [command pattern](Design-Patterns/Assets/행위%28Behavioral%29%20패턴/command%20pattern) | 코드를 수정하고 한국어 설명을 적었습니다(`Command`, `CommandInvoker`, `InputHandler`, `MoveCommand`, `MoveCommandReceiver`, `README`). |
| 행위 | [ObserverPattern](Design-Patterns/Assets/행위%28Behavioral%29%20패턴/ObserverPattern) | - |
| 행위 | [observer](Design-Patterns/Assets/행위%28Behavioral%29%20패턴/observer) | - |
| 행위 | [strategy pattern](Design-Patterns/Assets/행위%28Behavioral%29%20패턴/strategy%20pattern) | - |

## 여는 법

### Zombie-Multiplayer

재배포할 수 없는 에셋을 빼 두었기 때문에 그대로 열면 컴파일 오류가 납니다.
뺀 에셋은 Photon PUN 2(네트워크, 필수), Blink의 Animations Starter Pack(이동 애니메이션 5개), Hierarchy 2(에디터 도구, 없어도 됨), 종료 버튼 아이콘 그림입니다.

1. Unity 2021.3.15f1로 엽니다. 컴파일 오류 안내가 나오면 무시하고 엽니다.
2. Asset Store에서 `PUN 2 - FREE`와 Blink의 `Animations Starter Pack`을 받아 가져옵니다.
3. Photon 대시보드에서 앱을 만들고 `PhotonServerSettings`에 자기 App ID를 넣습니다.
4. `Assets/Scenes/GameUse Lobby` 장면을 실행합니다.

다시 받은 에셋으로 실행해 보지는 않았습니다.
자세한 내용과 화면은 [Zombie-Multiplayer/README.md](Zombie-Multiplayer/README.md)에 있습니다.

### Design-Patterns

Unity 2022.3.22f1로 `Design-Patterns` 폴더를 엽니다.

## 출처와 라이선스

저장소 전체에는 라이선스를 붙이지 않았습니다.
원본 예제의 권리는 각 원작자에게 있습니다.

- [Zombie-Multiplayer](Zombie-Multiplayer/)
  - 이제민의 책 『레트로의 유니티 게임 프로그래밍 에센스』 예제([Unity-Programming-Essence](https://github.com/IJEMIN/Unity-Programming-Essence))를 바꾼 것입니다.
  - 저자가 유니티짱 에셋을 제외한 예제와 에셋을 제약 없이 쓸 수 있다고 적어 두었습니다.
  - 이 프로젝트에는 유니티짱 에셋이 없습니다.
  - 레벨 3D 모델은 Kenney와 Quaternius의 CC0 모델입니다.
- [Design-Patterns](Design-Patterns/)
  - Naphier의 [unity-design-patterns](https://github.com/Naphier/unity-design-patterns)(CC0) 예제를 가져와 공부하며 정리한 것입니다.
  - Unity 공식 SOLID 예제와 Arial 글꼴은 재배포 허락을 확인하지 못해 뺐습니다.
