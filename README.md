<a href="https://digimom321-code.github.io/sillok/"><img src="assets/readme/sillok.jpg" width="100%" alt="實錄 실록 | Sillok — A workspace for legal practice"></a>

<p align="center">
  <strong><a href="https://digimom321-code.github.io/sillok/">실록 둘러보기 · Open demo</a></strong>
  &nbsp; · &nbsp; <a href="#tour">화면 따라가기</a>
  &nbsp; · &nbsp; <a href="#review">검증과 승인</a>
  &nbsp; · &nbsp; <a href="#english">English</a>
</p>

**실록은 법률가가 여러 AI 에이전트와 함께 서면을 쓰고, 번역하고, 논문과 강의를 준비하는 작업실입니다.** 사건마다 기록과 지시를 한곳에 모아 두고, 초안을 쓴 에이전트와 그 근거를 대조한 에이전트의 보고를 같은 대화에서 읽을 수 있습니다.

번역어 하나를 고치고 나면 그 표현을 쓴 서면도 찾아 고쳐야 했습니다. 새 대화창을 열면 왜 그렇게 옮겼는지부터 다시 설명하곤 했습니다. 실록을 만들 때 풀고 싶었던 문제도 여기에 있었습니다. 한 번 내린 결정과 그 이유를 다음 작업에 어떻게 이어 갈 수 있을까요?

> **이 저장소는 실록의 공개 체험판입니다.** 예시 자료와 미리 준비한 대화로 동작합니다. 가입이나 API 키 없이 열어 볼 수 있으며, 화면에서 내린 지시나 승인은 실제 에이전트를 실행하거나 원본 파일을 바꾸지 않습니다.

<a href="https://digimom321-code.github.io/sillok/"><img src="assets/readme/home.png" width="100%" alt="홈 화면 중앙의 비서와 서면작성·번역·논문작성·교육 작업실"></a>

## 네 작업실과 한 명의 비서

홈에서 인장을 누르면 해당 분야의 과제가 열립니다. 비서는 여러 과제의 진행 상황과 기한을 함께 살피고, 작업을 계속하려면 사용자가 결정해야 하는 일을 따로 모읍니다.

| 작업실 | 맡기는 일 | 직접 살펴볼 부분 |
| :--- | :--- | :--- |
| **狀 서면작성** | 쟁점마다 주장과 근거를 묶고 판례·조문을 원문과 대조합니다. | 인용한 문장이 판결의 어느 대목에 근거하는지 |
| **譯 번역** | 원문의 쪽과 각주 위치를 맞추고 법령·조약의 대역과 다른 표현을 찾습니다. | 용어를 바꾸면 역문과 용어집 어디까지 달라지는지 |
| **論 논문작성** | 문헌 조사, 집필, 독립 검토와 투고 형식 점검을 나눠 진행합니다. | 원문을 읽은 문헌과 서지만 확인한 문헌이 구분됐는지 |
| **敎 교육** | 수업과 스터디별로 학습 계획, 질문, 복습 기록을 관리합니다. | 지난 시간에 남은 질문을 다음 수업에서 어떻게 다룰지 |

<details>
<summary><strong>기능 카드 보기</strong> · Drafting, translation, research and teaching</summary>

<p align="center">
  <a href="assets/readme/features-02.jpg"><img src="assets/readme/features-02.jpg" width="48%" alt="서면작성 · 쟁점과 근거"></a>
  <a href="assets/readme/features-03.jpg"><img src="assets/readme/features-03.jpg" width="48%" alt="번역 · 쪽과 각주 대조"></a>
</p>
<p align="center">
  <a href="assets/readme/features-04.jpg"><img src="assets/readme/features-04.jpg" width="48%" alt="논문작성 · 조사부터 조판까지"></a>
  <a href="assets/readme/features-05.jpg"><img src="assets/readme/features-05.jpg" width="48%" alt="교육 · 수업과 스터디 관리"></a>
</p>

</details>

<a id="tour"></a>

## 서면 한 건을 따라가 보기

[체험판](https://digimom321-code.github.io/sillok/)을 열어 두면 **홈 → 회차 → 비서 대화 → 과제 대화 → 공유 → 할 일** 순으로 화면이 바뀝니다. 화면을 누르면 멈추고, **자동으로 둘러보기**를 누르면 다시 시작합니다. 처음에는 화재 손해배상 사건의 준비서면이 등장합니다.

### 1. 비서에게 진행 상황을 묻습니다

비서의 답변에서 **①**은 반박 초안, 인용 판례, 증거 목록의 진행 상황입니다. 상대방 주장 가운데 소멸시효 항변에 대한 반박이 남아 있습니다. **②**에는 변호사가 결정할 일이 따로 나옵니다. 표지와 목차를 갖춘 서식으로 제출할지, 간이 서식으로 제출할지 정해야 합니다.

<img src="assets/readme/brief-status.png" width="100%" alt="비서 대화 ① 반박 초안과 인용 판례, 증거 목록의 상태 ② 제출 서식 선택">

### 2. 초안의 근거를 확인합니다

과제 대화로 넘어가면 **③**에서 소멸시효 기산점에 관한 판례 검색과 인용 대장 대조를 확인할 수 있습니다. 초안이 나온 뒤에도 **④**에는 인용 검토를 다른 회차에 맡겼다는 문장이 남습니다. 이때는 아직 검증 결과를 기다리는 중입니다.

<img src="assets/readme/citation-review.png" width="100%" alt="과제 대화 ③ 판례 검색과 인용 대장 대조 ④ 별도 검증 회차에 보낸 인용 확인 요청">

### 3. 누가 답을 기다리는지 살핍니다

**회차**는 에이전트가 맡은 작업 한 단위입니다. 실록은 지시를 받아 작업을 나누고, 역할별로 모델과 추론 강도를 정해 병행할 수 있는 회차를 함께 실행합니다. **공유**에서는 화살표를 따라 요청과 회신이 오간 경로를 볼 수 있습니다. **할 일**의 **판정 남음**에는 회차가 끝난 뒤에도 다른 검토자의 확인이 필요한 항목이 남습니다.

<details>
<summary><strong>공유 화면 열기</strong> · 요청, 통지, 회신을 주고받는 작업실</summary>

<img src="assets/readme/messages.png" width="100%" alt="공유 화면의 기조실과 작업별 요청·통지·회신 경로">

</details>

<a id="review"></a>

## 검증과 승인

### 합의부가 판례 하나를 뺀 이유

**합의부 → 최근 질문**에서 **약관의 전속관할 합의가 소비자에게 미치는 효력 범위**를 열어 보세요. **①**이 여러 모델에 보낸 질문입니다. **②**의 예시 보고서에서 네 모델은 같은 조문을 근거로 들었습니다. 답변에 등장한 사건 다섯 건 중 한 건은 공식 원문에서 확인되지 않아 최종 결론에서 제외됐습니다.

<img src="assets/readme/council.png" width="100%" alt="합의부 ① 검토 질문 ② 대조한 근거와 판례 한 건을 제외한 이유">

### 승인하면 어떤 문서가 바뀔까요?

**경보 → 결정 대기 → 결정 카드 화면**에서 각 제안의 **허용** 줄을 읽어 보세요. 아래 **①**을 승인하면 인용 대장에 문헌이 추가되고, **②**를 승인하면 번역문의 해당 표현과 용어집이 함께 바뀝니다. 적용 범위를 더 살펴보고 싶을 때는 **보류**할 수 있습니다.

<img src="assets/readme/decisions.png" width="100%" alt="서로 다른 두 승인 범위 ① 인용 대장에만 추가 ② 역문과 용어집을 함께 수정">

<details>
<summary><strong>설계 카드 보기</strong> · 업무 배분, 합의부, 검토 과정</summary>

<p align="center">
  <a href="assets/readme/design-04.jpg"><img src="assets/readme/design-04.jpg" width="32%" alt="에이전트별 집필과 검증 역할"></a>
  <a href="assets/readme/design-07.jpg"><img src="assets/readme/design-07.jpg" width="32%" alt="합의부에 두 번째 의견을 구하는 방법"></a>
  <a href="assets/readme/design-08.jpg"><img src="assets/readme/design-08.jpg" width="32%" alt="자료에서 사용자 검토로 이어지는 과정"></a>
</p>

</details>

## 다음 작업에 남는 것

서고에는 원문과 서지 정보를, **세컨드 브레인**에는 표시한 대목과 읽으면서 남긴 메모를 보관합니다. 실록은 사용자가 문장을 고쳐 달라고 한 이유에서 반복되는 선호를 찾아, 다음 집필에 참고할 수 있도록 기록합니다.

**논문작성 → 과제 선택 → 연결된 노트**에서 점을 하나 누르면 오른쪽에 해당 노트가 열립니다. 한 과제에서 읽은 문헌이 다른 과제의 어느 쟁점과 연결되는지 살펴볼 수 있습니다.

<img src="assets/readme/notes.jpg" width="100%" alt="독일어 논문 번역 과제에서 연결된 연구 노트를 펼친 예시">

<details>
<summary><strong>기능 카드 보기</strong> · 인용 등급과 수정 기록</summary>

<p align="center">
  <a href="assets/readme/features-07.jpg"><img src="assets/readme/features-07.jpg" width="48%" alt="원문 확인 수준에 따른 인용 등급"></a>
  <a href="assets/readme/features-08.jpg"><img src="assets/readme/features-08.jpg" width="48%" alt="수정 지시와 세컨드 브레인"></a>
</p>

</details>

<details>
<summary><strong>실록의 출발점</strong> · 단권화에서 Legal Pad를 거쳐 실록까지</summary>

법 공부를 할 때는 교과서 어느 쪽을 펼치더라도 다른 장이나 과목에서 읽은 내용이 함께 떠오르는지를 스스로 이해의 기준으로 삼았습니다. 2016년 무렵 고등학교 친구와 만든 법률가의 노트 **Legal Pad**에도 이 생각이 담겨 있었습니다. 실록에서는 그 연결을 읽기와 집필, 검토 과정에까지 이어 보았습니다.

<p align="center">
  <a href="assets/readme/origins-02.jpg"><img src="assets/readme/origins-02.jpg" width="32%" alt="단권화와 지식의 연결"></a>
  <a href="assets/readme/origins-04.jpg"><img src="assets/readme/origins-04.jpg" width="32%" alt="읽은 페이지와 당시의 질문"></a>
  <a href="assets/readme/origins-14.jpg"><img src="assets/readme/origins-14.jpg" width="32%" alt="Legal Pad에서 실록까지"></a>
</p>

[제작 배경 전문 · Developer’s Note #1](https://www.linkedin.com/feed/update/urn:li:activity:7532730962581954560/)

</details>

<a id="english"></a>

## Sillok in English

**Sillok is a workspace for legal drafting, translation, research and teaching.** The assistant coordinates several AI agents around a shared case file. A lawyer can ask one agent to draft an argument, another to check the cited judgments and a third to challenge the reasoning.

[Open the Korean-language demo](https://digimom321-code.github.io/sillok/) and let the guided tour run. Click anywhere to pause, then select **자동으로 둘러보기** to resume. The first pass follows a fire-damage claim. Notice how the assistant separates the filing decision from the drafting work, and how the draft still shows a pending citation check.

For a separate example, open **합의부** (Council) and select the first question under **최근 질문**. Four models agreed on the statutory basis, yet one case was excluded because the reviewers could not verify it. Under **경보** (Alerts), the decision cards show exactly which records an approval would change.

This repository contains the self-contained demo with sample data and scripted responses. Open [index.html](index.html) locally after downloading the repository, or use the hosted demo. No account, API key or model installation is required.

---

[실록 체험판](https://digimom321-code.github.io/sillok/)　·　[개발자 GitHub](https://github.com/digimom321-code)　·　[LinkedIn](https://www.linkedin.com/in/dr-eui-seok-kim-b736b49b/)　·　[Instagram](https://www.instagram.com/sillok.ide/)
