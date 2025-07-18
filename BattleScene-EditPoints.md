* PlayerData : Line15 부터 수정했습니다(임시 데미지,힐링 함수)

다만 MaxHP가 없기에 Heal함수 실행시 Max이상 회복 될 것 같은데 제가 모르는 제약변수로 사용할게 있으면 알려주시면 도움이 될 것 같습니다!



<img width="1843" height="230" alt="image" src="https://github.com/user-attachments/assets/8a71541e-8ace-447d-856e-2f0bbb486408" />
기본적인 출력 연출은 구현해 놓았습니다.
보기 깔끔하게 추가 디벨롭이 필요할 것 같습니다.

BattleScene : 150 (Timer()함수)

<img width="1787" height="100" alt="image" src="https://github.com/user-attachments/assets/3cbdaf97-7753-4a8e-af5d-1ebe42743e34" />
에셋중에 화살표를 이미 구해두셨더라구요 SpriteRenderer를 찾지 못해 적용하진 못했습니다

BattleScene : 145 (RenderingNotes()함수)

<img width="743" height="299" alt="image" src="https://github.com/user-attachments/assets/29e757ce-56d7-4cb9-8093-c9c25c0e8e70" />

RtanRPG.FSM.MonsterStates.Idle,Attack,Die에 각각 해당하는 이미지 렌더링 설정 해야합니다.


<img width="1025" height="41" alt="image" src="https://github.com/user-attachments/assets/6ef729e4-810a-4831-b999-862f7f7bfed2" />

<img width="1250" height="84" alt="image" src="https://github.com/user-attachments/assets/49cf72f7-5169-46c0-abf9-ef3f97f691cc" />
둘 다 BattleScene의 해당 줄에 존재하는데 후자는 추후 playerData가 

null을 리턴하지 않을때 주석 해제하면 될 것 같습니다.

monsterHit은 playerData가 null이 아니고 몬스터 지정 시퀀스를 만들어야 할 것 같습니다.
현재 구상으로는 별도의 몬스터 타게팅 index와 bool값을 만들고(혼동 방지)
불값이 true인동안 update를 리턴시키면 될 것 같습니다


현재 진행도

https://github.com/user-attachments/assets/c9ca47ad-1670-4481-ae6d-e6ffeda42c52



부득이하게 제가 나머지 진행을 못할 시 로컬 세팅입니다.

<img width="511" height="225" alt="image" src="https://github.com/user-attachments/assets/fcd3672f-2cff-49e2-b44e-d4182189a370" />
메인씬

<img width="654" height="270" alt="image" src="https://github.com/user-attachments/assets/5b417733-7f01-40c1-9eb9-b7203d682f9c" />

씬 팩토리(현재 두개있으니 조심)
그 외 제이슨 맵데이터 >=3이어야 하는부분

