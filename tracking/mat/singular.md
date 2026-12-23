---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 싱귤러

### 전환 추적 코드 생성하기 <a href="#create-conversion-code" id="create-conversion-code"></a>

{% stepper %}
{% step %}
**전환 및 추적 연동**

<figure><img src="https://1103230780-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6C6VnjnrKC0ixISOKw0d%2Fuploads%2FokITefTS9bsZJon0reTo%2FGroup%20335.png?alt=media&#x26;token=15cffb8e-1a21-42b8-9f77-5a954e6a7e52" alt=""><figcaption></figcaption></figure>

전환 및 추적 연동 설정은 아래 경로에서 가능해요.

광고계정 접속 → 광고 도구 \[전환 및 추적 연동] 선택
{% endstep %}

{% step %}
**전환 추적 코드 생성**

<figure><img src="https://1103230780-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6C6VnjnrKC0ixISOKw0d%2Fuploads%2F3SwplSSfnwMqOrPxQpjJ%2F%E1%84%83%E1%85%A9%E1%86%BC%E1%84%8B%E1%85%B4%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%8F%E1%85%A9%E1%84%83%E1%85%B3%20%E1%84%89%E1%85%A2%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC-3.png?alt=media&#x26;token=ca7d400f-a986-4e16-aa13-e96839f43d33" alt=""><figcaption></figcaption></figure>

코드명과 연동 방식, 연동 업체를 선택하여 코드를 생성하고 생성한 전환 추적 코드 ID를 복사해주세요.
{% endstep %}
{% endstepper %}

***

### 싱귤러 연동하기 <a href="#connect-singular" id="connect-singular"></a>

{% stepper %}
{% step %}
**싱귤러 연동 경로**

싱귤러 연동 링크 생성은 아래 경로에서 가능해요.

Attribution → Partner Management 메뉴 선택 → Add a Partner 버튼을 클릭 → \[Toss] 앱 검색
{% endstep %}

{% step %}
**연동 활성화**

Partner Configuration > Attribution Postback & Settings > Tracking Code에 토스 플랫폼에서 발급받은 전환추적코드 ID를 넣어주세요.

상세한 가이드는 [Singular 연동 가이드](https://support.singular.net/hc/en-us/articles/360053018851-How-to-Configure-Partner-Settings-and-Postbacks)를 참고해주세요.
{% endstep %}
{% endstepper %}

***

### 전환 이벤트 연동하기 <a href="#event-mapping" id="event-mapping"></a>

토스애즈에서 수집하는 전환 이벤트 항목은 아래와 같아요.

<table><thead><tr><th>토스애즈 이벤트 라벨</th><th>Singular 이벤트 라벨</th><th width="176.26995849609375">이벤트명</th></tr></thead><tbody><tr><td>AD_IMPRESSION</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>인앱 광고 노출</td></tr><tr><td>ADD_TO_CART</td><td>sng_add_to_cart</td><td>장바구니 추가</td></tr><tr><td>ADD_TO_WISHLIST</td><td>sng_add_to_wishlist</td><td>위시리스트 추가</td></tr><tr><td>APP_DEEPLINK_OPEN</td><td>sng_attr_deep_link</td><td>딥링크 앱 오픈</td></tr><tr><td>APP_OPEN</td><td>sng_start_trial</td><td>앱 오픈</td></tr><tr><td>APPLY_SCREENING</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>가심사 조회</td></tr><tr><td>FIRST_PURCHASE</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>첫 구매</td></tr><tr><td>GET_OFFER</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>쿠폰 다운로드</td></tr><tr><td>INITIATE_CHECKOUT</td><td>sng_checkout_initiated</td><td>결제 시작</td></tr><tr><td>INSTALL</td><td>install</td><td>설치</td></tr><tr><td>LEAD_COLLECTION</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>잠재 고객</td></tr><tr><td>LEVEL_ACHIEVED</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>레벨 달성</td></tr><tr><td>PAGE_VIEW</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>페이지 조회</td></tr><tr><td>PRE_REGISTER</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>사전 예약</td></tr><tr><td>PRODUCT_VIEW</td><td>sng_content_view</td><td>상품 조회</td></tr><tr><td>PURCHASE</td><td>sng_ecommerce_purchase</td><td>결제</td></tr><tr><td>SEARCH</td><td>sng_search</td><td>검색</td></tr><tr><td>SIGNIN</td><td>sng_login</td><td>로그인</td></tr><tr><td>SIGNUP</td><td>sng_complete_registration</td><td>회원가입</td></tr><tr><td>SUBSCRIBE</td><td>sng_subscribe</td><td>구독</td></tr><tr><td>TUTORIAL</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>튜토리얼</td></tr><tr><td>VIEW_HOME</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>홈 조회</td></tr><tr><td>VIEW_LIMIT</td><td>담당 AM과 상의 (아래 안내 참고)</td><td>한도 조회</td></tr></tbody></table>

{% hint style="warning" %}
**일부 이벤트는 담당 AM에게 별도로 요청해야 해요.**

표에서 '담당 AM과 상의'로 적힌 이벤트는 Singular 설정과 별개로 토스애즈에서 추가 작업이 필요해요. 게임 이벤트 `TUTORIAL`, `LEVEL_ACHIEVED`도 여기에 해당해요. 광고주 SDK 이벤트와 토스애즈 이벤트를 매핑하는 방법은 담당 AM과 상의해 주세요.
{% endhint %}

{% hint style="success" %}
연동 후 전환 추적을 위해서는 소재를 새롭게 세팅해야 해요.

* 랜딩 URL은 전환 추적 템플릿으로 생성한 랜딩 URL로 입력해 주세요.

Singular 이벤트 라벨은 Singular에서 사용 중인 기본 명칭으로 기재되었어요. 자사 서비스에서 발생하는 이벤트를 기준으로 [토스애즈의 표준이벤트](../tag/tracked-events.md)와 가장 적절한 이벤트에 매핑해 주세요.

**구매 유도하기(카탈로그 연동)**&#xB97C; 운영한다면 상품 정보(product)를 받기 위해 토스애즈와 따로 연동해야 해요. 구매 이벤트에서 product\_id로 쓰는 파라미터를 미리 확인해 토스애즈 담당자 또는 채널톡으로 알려 주세요.
{% endhint %}

***

### 전환 추적 링크 필수/권장 항목 안내 <a href="#singular-link-parameters" id="singular-link-parameters"></a>

토스애즈에서 **싱귤러**를 통해 광고 성과를 추적할 때 전환 추적에 필요한 **필수 항목**과 **권장 항목**을 올바르게 설정해야 정확한 데이터를 확인할 수 있어요.

#### 필수 항목 <a href="#required-parameters" id="required-parameters"></a>

아래 항목들은 서로 짝을 지어 꼭 랜딩 URL에 포함해 주세요.

필수 항목이 누락되면 **어떤 광고에서 전환이 발생했는지 확인하기 어렵고 싱귤러 대시보드에서도 데이터가 정확하게 집계되지 않을 수 있어요.**

<table><thead><tr><th width="187.420166015625">항목</th><th>값</th><th>설명</th></tr></thead><tbody><tr><td>cl</td><td>{TOSS_TK_CLICK_ID}</td><td>클릭 ID</td></tr><tr><td>idfa / aifa / ad_id</td><td>{IDFA} / {AIFA} / {USER_ADID}</td><td>디바이스 광고 ID</td></tr><tr><td>pcid</td><td>{TOSS_CID}</td><td>캠페인 ID</td></tr></tbody></table>

#### 권장 항목 <a href="#recommended-parameters" id="recommended-parameters"></a>

아래 항목들은 랜딩 URL에 함께 넣는 것을 권장해요.

권장 항목이 빠지거나 잘못 설정되면 **캠페인/광고그룹/소재 단위 성과를 세부적으로 확인하기 어렵고 싱귤러 표준 키와 맞지 않아 트래킹이 누락되거나 잘못 동작할 수 있어요.**

<table><thead><tr><th width="146.79949951171875">항목</th><th>값</th><th>설명</th></tr></thead><tbody><tr><td>pcrid</td><td>{TOSS_CREATIVE_ID}</td><td>소재 ID</td></tr><tr><td>site_id</td><td>{SITE_ID}</td><td>매체 ID</td></tr><tr><td>pcn</td><td>{CAMPAIGN_NAME}</td><td>캠페인명</td></tr><tr><td>pcrn</td><td>{CREATIVE_NAME}</td><td>광고 소재명</td></tr><tr><td>pscn</td><td>{ADGROUP_NAME}</td><td>광고 그룹명</td></tr></tbody></table>

#### 링크 구성 예시 <a href="#link-example" id="link-example"></a>

모든 <mark style="color:red;">**필수**</mark>**/**<mark style="color:blue;">**권장**</mark> 항목이 포함된 예시 링크

> https://sng.link/abc?<mark style="color:red;">**cl={TOSS\_TK\_CLICK\_ID}\&idfa={IDFA}\&aifa={AIFA}\&ad\_id={USER\_ADID}\&pcid={TOSS\_CID}**</mark>&<mark style="color:blue;">**pcrid={TOSS\_CREATIVE\_ID}\&site\_id={SITE\_ID}\&pcn={CAMPAIGN\_NAME}\&pcrn={CREATIVE\_NAME}\&pscn={ADGROUP\_NAME}**</mark>

{% hint style="success" %}
**링크 설정 Tip**

* 콘솔에서 제공하는 click attribution link를 그대로 활용하면 필수/권장 항목을 놓치지 않을 수 있어요.
  * 자세한 설정 방법은 [싱귤러 트래킹 링크 생성 가이드](https://support.singular.net/hc/en-us/articles/360041317471-Creating-Website-Links)를 참고해 주세요.
* 이벤트 매핑이 잘못되면 실제 전환 데이터가 빠질 수 있으니 필수 항목의 구조를 꼭 확인해 주세요.
* Tracking URL에서 수정이 필요한 항목은 캠페인 설정 시 **소재 URL** 섹션에서 다시 확인할 수 있습니다.
{% endhint %}
