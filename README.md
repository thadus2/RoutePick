# RoutePick

지도에서 주변 장소를 찾고, 이동 경로에 따라 들를 곳을 추천받는 웹 서비스입니다. 저는 채팅으로 추천받은 장소들을 **버튼 한 번으로 지도에 모아 보는 기능**을 만들었습니다.

**국립한밭대학교 캡스톤디자인** · 2025.03 – 2025.12 · 3인 팀  
React · TypeScript · Spring Boot · Gemini API · 카카오 로컬 API

[팀 저장소와 실행 방법](https://github.com/givenjun/routepick#readme) · [지도 연동 구현 커밋](https://github.com/givenjun/routepick/commit/56fda7a655e4a66d0e56e004a9d24a408eac1378)

## 추천받은 장소를 다시 검색하지 않도록

> 대전 유성온천역 근처에서 산책하고 들를 만한 카페 세 곳을 추천해 줘.

추천 목록을 받은 뒤 궁금한 건 세 곳이 서로 얼마나 떨어져 있는지였습니다. 장소 이름을 하나씩 복사해 검색하는 대신, 채팅에 표시한 장소 카드를 그대로 지도 검색에 활용했습니다.

### 채팅에서 지도로 넘어가는 과정

1. **추천 요청** · React에서 최근 대화 최대 10개를 묶어 [`POST /api/v1/gemini/ask`](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-back/src/main/java/com/capstone/board_back/controller/GeminiController.java#L24-L32)로 보냅니다. Spring Boot는 `RestTemplate`으로 Gemini를 호출합니다.
2. **카드 표시** · 응답에 `places`가 있으면 장소별로 카드를 만들고 목록 아래에 [Route Pick 버튼](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-front/src/components/ChatBot/ChatWindow/index.tsx#L238-L252)을 표시합니다. 일반 대화는 텍스트로 보여 줍니다.
3. **위치 검색** · 버튼을 누르면 각 카드의 `place_name`으로 [`POST /api/v1/gemini/map-search`](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-back/src/main/java/com/capstone/board_back/controller/GeminiController.java#L34-L49)를 호출합니다. 서버는 [카카오 키워드 검색](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-back/src/main/java/com/capstone/board_back/service/GeminiService.java#L47-L84)으로 장소명과 좌표, 도로명 주소를 가져옵니다.
4. **지도 표시** · [`Promise.all`로 검색을 병렬 처리](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-front/src/components/ChatBot/ChatWindow/index.tsx#L161-L202)하고, 결과가 있는 장소마다 첫 번째 후보를 골라 지도에 마커로 표시합니다.

## 채팅에는 답이 왔는데 지도 버튼이 사라졌습니다

개발 중에 추천 장소가 JSON 원문으로 채팅창에 그대로 나타나는 경우가 있었습니다. 장소 목록을 읽어야 카드와 버튼을 그릴 수 있는데, 파싱에 실패하면 화면에서 답변 전체를 일반 텍스트로 처리하고 있었습니다.

| 응답 형태 | 현재 처리 | 화면에 보이는 결과 |
| --- | --- | --- |
| `places`가 포함된 정상 JSON | 장소 배열을 읽음 | 장소 카드와 지도 버튼 |
| 마크다운 코드 블록 안의 정상 JSON | 서버에서 중괄호로 둘러싸인 본문을 추출한 뒤 파싱 | 장소 카드와 지도 버튼 |
| 본문 자체가 깨진 JSON 문자열 | 파싱에 실패하면 텍스트로 처리 | 원문이 노출되고 지도 버튼이 사라짐 |

[서버에서 코드 블록을 처리하는 부분](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-back/src/main/java/com/capstone/board_back/service/GeminiService.java#L197-L218) · [React에서 응답을 구분하는 부분](https://github.com/givenjun/routepick/blob/979a16a22e48d20ec916f73cf7b1f3a3fabf4f00/board-front/src/hooks/chatbot.hook.ts#L102-L139)

프롬프트에 JSON 예시를 넣고 코드 블록을 걷어 내는 것만으로는 모든 응답을 처리할 수 없었습니다. 다시 구현한다면 서버에서 `places`가 배열인지, 각 항목에 검색할 장소명이 있는지 검사하고, 검증에 실패하면 사용자가 다시 요청할 수 있도록 안내하겠습니다.

지도 검색에도 개선할 점이 있습니다. 같은 이름의 지점이 여러 곳이면 첫 검색 결과가 추천한 곳과 다를 수 있습니다. 추천 주소와 검색 결과의 지역을 대조한 뒤 마커를 표시하는 방법을 고려하고 있습니다.

## 팀에서 맡은 일

처음으로 요구사항을 정하는 단계부터 최종 발표까지 참여한 프로젝트입니다. 세 명이 함께 ERD와 REST API 명세를 작성했고, 저는 React 화면 개발과 Spring Boot의 Gemini API 연동, 추천 장소의 지도 표시를 맡았습니다. 최종 발표에서는 팀을 대표해 서비스를 소개했습니다.
