# 중요한 사항

## 트레이닝 시스템

* 각 미션이 구현된 유즈맵을 MagiBot vs Computer로 플레이합니다. 경기가 끝나면 console로 아래와 같이 점수가 표시됩니다.
```
[2018-06-22 04:07:19.342] [INFO ] [  905] Traning finished.
[2018-06-22 04:07:19.342] [INFO ] [  905] 	 Result: Success
[2018-06-22 04:07:19.342] [INFO ] [  905] 	 Score: 40000595
[2018-06-22 04:07:19.342] [INFO ] [  905] 	 Frame count: 905
[2018-06-22 04:07:19.343] [INFO ] [  905] 	 Remain alliance HP: 40
[2018-06-22 04:07:19.343] [INFO ] [  905] 	 Remain enemy HP: 0
[2018-06-22 04:07:19.343] [INFO ] [  905] 	 Killed alliance units count: 0
[2018-06-22 04:07:19.343] [INFO ] [  905] 	 Killed enemy units count: 1
```
* 미션이 구현된 유즈맵은 ./data/Maps/Training/에 위치합니다.
* 유즈맵 게임을 자동으로 계속 돌리면서 MagiBot을 개선합니다.

| 맵 이름 | 설명 | 제한 프레임 | 최고점수 | 영상 |
|---|---|---|---|---|
| Marine1_vs_Zergling1 | 마린 1마리 vs 저글링 1마리 전투. 적군 저글링이 Attack Move로 이동하던 도중에 아군 마린을 만난 상황. | 500 | 40000251 | https://youtu.be/Drt7vwkpMUI |
| Marine1_vs_Zealot1 | 마린 1마리 vs 질럿 1마리 전투. 적군 질럿이 Attack Move로 이동하던 도중에 아군 마린을 만난 상황. | 1500 | 40000595 | https://youtu.be/uueuenqu5Ss |