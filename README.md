# RecSys
같은 사용자 정보 입력에 대하여
<img width="759" height="466" alt="스크린샷 2026-01-13 230300" src="https://github.com/user-attachments/assets/f1ceb429-1158-4725-8297-088803a3010f" />

autoint+ 추천결과 (epoch 5)
<img width="571" height="362" alt="스크린샷 2026-01-13 235414" src="https://github.com/user-attachments/assets/6aa66094-f1c8-43ee-9dd3-3866f0204011" />

다른 하이퍼파라미터는 그대로 두고 epoch만 5 -> 10으로 증가시킴(로스가 커서,,,,)
autoint+ 추천결과 (epoch 10)
<img width="654" height="409" alt="image" src="https://github.com/user-attachments/assets/78ded56f-c2a9-4bac-9aae-2452a28ac34e" />

얼마나 차이가 있겠냐만은... 일단 원래 사용자가 4점 이상 평점을 준 영화들의 장르에는 대충 보기에도 genre1에는 Action 아니면 Drama 이고, genre2에 Adventure가 좀 보이는데, 위에 epoch 5가 Drama 외에도 Adventure 한 편 정도 추천하는 거 같고, epoch 10에는 너무 Drama만 추천해주는 거 같다.
아무래도 Drama에 높은 평점을 줘서 학습할수록 확실하게 좋아할만한 걸 추천하는 걸까 싶기도 하지만, 다양성은 오히려 epoch 5일때 아주 쪼끔 더 있는 거 같다.
단정할 수 없긴 하지만....! 그리고 두 결과에서 다 아이러니하게 Documentary 2편을 추천했는데, 사용자 4점 이상 평점 영화에는 Documentary 장르가 없다.
내가 그냥 생각해봤을때는 genre가 다른 어떤 메타데이터보다 중요하게 작용할 가능성이 클 거 같은데, 모델이 봤을때는 아닐 수도 있을까?
<img width="1513" height="681" alt="image" src="https://github.com/user-attachments/assets/91b26868-36b6-4cff-a4fb-f4e865927168" />

학습을 더 해보면 추천결과가 또 어떻게 바뀔지, 확실한 취향을 저격해서 Drama 장르로만 추천할지, 아니면 다양하게 Action 장르나 Adventure 장르까지 추천해줄지 궁금하다. 아무래도 필터버블 현상을 막기 위해 의외성 장치를 도입한다는 이론을 접해서인지 다양하게 추천하는 게 좋은 거 같다.
또한, 다른 관건은 학습할수록 모델은 사용자가 좋아하지 않을 가능성이 높은 Documentary 장르를 덜 추천할 수 있을까?
이런 것들이 궁금해서 epoch을 한 20으로 증가시켜 봤다. (사용자 정보 입력은 동일하게 유지)

autoint+ 추천결과 (epoch 20)
<img width="655" height="406" alt="image" src="https://github.com/user-attachments/assets/e67f4e79-da61-45b9-bbad-e24212bd49be" />

epoch 20까지 학습시켰을때는, 생각했던 것보다 다양하게 추천해주었고, Documentary 2편을 동일하게 추천했다.
