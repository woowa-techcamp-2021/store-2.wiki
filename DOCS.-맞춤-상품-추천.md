## 맞춤 상품 추천 방식

사용자의 상품 열람 기록을 저장하고 해당 기록을 바탕으로 상품을 추천해줍니다.

## 어떻게?

한국어 AI 언어 모델인 [KoBERT](https://sktelecom.github.io/project/kobert/)를 이용한 문장 유사도 측정을 통해 이루어집니다.<br>
실시간으로 연산해서 추천하면 좋겠지만 아이템의 개수가 적고 시간이 제한적이라<br>
상품들 간의 코사인 유사도를 미리 연산해서 DB에 저장해놓고<br>
프론트에서 사용자의 열람기록과 함께 추천 상품 요청 시 백엔드에서 불러와서 비교한 다음 추천하는 방식으로 맞춤 추천이 이루어집니다<br>

## 왜?

배민문방구에는 특수한 상품과 중복되는 상품들을 제외하고 나면 약 170개 정도의 상품이 있는데<br>
초기에는 이 데이터들만 가지고는 학습이 불가능할 것 같다고 판단하여<br>
[TF-IDF](https://ko.wikipedia.org/wiki/Tf-idf) 기반으로 코사인 유사도를 측정해서 추천을 하려했습니다.<br>
하지만 상품 갯수가 적고 특수한 단어(을지로, ㅋㅋ, 요모포켓 등)이 많고<br>
세분화 되어 있지 않은 카테고리 역시 측정에 이용할 수가 없어서 0점인 관계가 많이 나와서<br>
제대로 된 추천을 하지 못할 것이라 생각했습니다<br>
### TF-IDF 기반 코사인 유사도
![image](https://user-images.githubusercontent.com/86910140/130839127-c4436704-4bf8-43c1-9457-009f550a300e.png)

그래서 학습없이도 준수한 성능을 낼 수 있는 사전학습된 범용 언어 모델인 KoBERT를 사용했습니다<br>
완벽하진 않지만 의미가 벡터로 임베딩 되어서 그런지 TF-IDF 보다 좀 더 개선된 결과를 얻을 수 있었습니다.<br>

### KoBERT 코사인 유사도
<img src='https://user-images.githubusercontent.com/86910140/130841797-6d94aebc-d5d6-4999-a2f0-98f9f03f34de.png' width='50%'/>

## 아쉬운 점
 - 상품의 수(데이터 수)가 적어서 아쉬웠다.
 - 상품의 상세 정보가 텍스트가 아닌 이미지로 되어 있어서 상품 이름으로만 유사도를 구할 수 있어서 아쉬웠다.
 - 사용자의 상품 열람기록 뿐만 아니라 주문기록, 좋아요 등으로 추천을 개선할 수 있었을 것 같았다.

## 참고

 - https://wikidocs.net/book/2155 <br>
 - https://www.youtube.com/channel/UCPq01cgCcEwhXl7BvcwIQyg <br>
 - https://github.com/BM-K/KoSentenceBERT_SKT <br>

<img src='https://pbs.twimg.com/media/EJURnS0UEAAohfW.jpg' width='50%'/>