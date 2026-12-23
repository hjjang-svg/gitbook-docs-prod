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
    visible: false
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 비즈머니 관리

{% hint style="info" icon="folder-check" %}
### \[운영 정책 변경 안내] <a href="#business-wallet-migration" id="business-wallet-migration"></a>

* **2026년 4월**부터 광고비는 '[비즈니스 월렛](https://business-wallet.gitbook.io/guide)'에서 관리해요.
  * 기존 **'광고머니'는** **'비즈머니(비즈니스 머니)'**&#xB85C; 이름이 바뀌었어요.
{% endhint %}

{% hint style="warning" %}
### \[마이너스 잔액 안내] <a href="#negative-balance" id="negative-balance"></a>

* 충전한 비즈머니가 모두 소진되면, 집행 중인 광고는 **자동으로 중단돼요. 단, 쿠폰을 사용한 캠페인은 사용 기간 안의 쿠폰 금액이 남아 있으면 계속 집행돼요.**
  * 중단이 반영되는 동안이나 캠페인을 종료한 이후에도 유효한 광고 클릭이나 집행이 발생하면 마이너스 잔액이 생길 수 있어요.
{% endhint %}

### **비즈머니란?** <a href="#what-is-bizmoney" id="what-is-bizmoney"></a>

비즈머니는 토스애즈에서 광고 집행 시, 비용을 결제하는 데 사용돼요.

* **유상머니**
  * 신용카드, 가상계좌, 토스페이 결제를 이용하여 직접 충전 후 사용해요.
* **무상머니**
  * 토스에서 프로모션, 이벤트 진행 등으로 인해 지급해요.
  * 무상머니는 지급 시 설정된 만료일까지 사용이 가능하며, 만료 기한이 지나면 자동으로 소멸돼요.
  * 무상머니와 유상머니가 모두 있는 경우, 만료일 기한이 가까운 무상머니부터 **자동**으로 우선 **소진**돼요.
  * 무상머니는 광고계정의 모든 캠페인에 함께 쓰여요. 특정 캠페인을 골라서 쓸 수는 없어요.
  * 특정 캠페인에만 쓸 수 있는 광고비는 무상머니와 별도로 지급되는 쿠폰(전용 무상머니)이에요. 쿠폰은 무상머니 잔액에 포함되지 않고, \[쿠폰함]에서 따로 확인해요. [쿠폰 알아보기](coupon.md#about-coupon)

***

### **비즈머니 관리** <a href="#bizmoney-history" id="bizmoney-history"></a>

\[비즈머니] 메뉴에서 소진된 비즈머니 내역을 확인하고 충전·환불을 이용할 수 있어요.

쿠폰을 받은 적이 있으면 오른쪽 위에 **\[쿠폰함]** 버튼이 보여요. 쿠폰으로 쓴 금액은 내역의 **전용 무상머니 (쿠폰)** 열에 표시돼요. [쿠폰 알아보기](coupon.md#coupon-box)

![](../.gitbook/assets/notion-06-mxvyo0engxved.png)

* 비즈머니 관리 화면에서 \[전체], \[소진], \[환급], \[소진 예정], \[충전·환불] 버튼을 눌러 상세 내역을 확인할 수 있어요.
  * 당일 발생한 충전, 소진, 환불 내역과 잔액은 **실시간으로 반영되지 않아 일치하지 않을 수 있어요.**
  * \[소진 예정]: 광고 집행을 위해 미리 차감해 둔 금액을 확인할 수 있어요. 소진이 끝나면 남은 금액은 비즈머니로 다시 돌려받아요. 후불 계정은 후불 한도로 돌려받아요.
    * 일주일 방문 미션(협력광고)의 집행 기간이나 일 예산을 바꾸면 추가 결제한 만큼 늘고, 결제 취소한 만큼 줄어요.
  * \[소진]: 집행 확정된 금액을 확인할 수 있어요.
  * \[충전·환불]: 비즈니스 월렛 페이지에서 충전·환불 내역을 확인할 수 있어요.
* 충전한 비즈머니가 모두 소진되면, 집행 중인 광고는 **자동으로 중단돼요. 단, 쿠폰을 사용한 캠페인은 사용 기간 안의 쿠폰 금액이 남아 있으면 계속 집행돼요.**
  * 중단이 반영되는 동안이나 캠페인을 종료한 이후에도 유효한 광고 클릭이나 집행이 발생하면 마이너스 잔액이 생길 수 있어요.

***

### 비즈머니 충전하기 <a href="#bizmoney-charge" id="bizmoney-charge"></a>

{% stepper %}
{% step %}
\[비즈머니] 메뉴 → 상단 우측 \[충전] 버튼 클릭

<figure><img src="../.gitbook/assets/2. 광고비 충전.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
충전 금액 선택 후 \[다음] 클릭 → 결제 방법 \[가상계좌], \[카드번호 결제], \[토스페이] 중 하나 선택

<figure><img src="../.gitbook/assets/3. 광고비 충전 방법.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
결제 완료 후, 총 잔액 또는 충전 내역 확인

<figure><img src="../.gitbook/assets/03_이미지_비즈머니 충전하기_step 3.png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

***

### 비즈머니 자동 충전하기 <a href="#auto-charge" id="auto-charge"></a>

비즈머니가 모두 소진되면 광고는 자동으로 중단돼요. 단, 쿠폰을 사용한 캠페인은 사용 기간 안의 쿠폰 금액이 남아 있으면 계속 집행돼요.

중단을 원하지 않는 경우 자동 충전 기능을 활성화하는 것을 권장해요.

자동 충전을 설정하면, 충전 조건과 금액, 하루 최대 한도를 직접 설정할 수 있어요.

<figure><img src="../.gitbook/assets/5. 자동 충전하기.png" alt=""><figcaption></figcaption></figure>

자동 충전에 사용할 결제 수단은 **계정장 권한이 있는 구성원만 등록·변경·삭제할 수 있어요.**

구성원 권한을 가진 경우 자동 충전 조건과 결제 수단 정보만 조회할 수 있어요.

<figure><img src="../.gitbook/assets/6. 결제 수단 등록.png" alt=""><figcaption></figcaption></figure>

광고계정 단위로 **카드는 1개만 등록할 수 있으며 추가 등록은 불가해요.**

* 결제 수단은 개인 카드 또는 법인 카드 중 선택해 등록할 수 있어요.
* **자동 충전 조건**은 최소 1만 원부터 최대 50만 원까지 설정할 수 있어요.
* **자동 충전 금액**은 10만 원부터 500만 원까지 선택할 수 있고, 직접 입력하면 1,000만 원까지 넣을 수 있어요.
* **일 최대 한도**는 5만 원부터 1,000만 원까지 설정할 수 있고, 자동 충전 금액보다 낮게는 설정할 수 없어요.
* 카드 정보 변경, 분실, 정지 등으로 결제가 불가능한 경우 자동 충전은 **자동으로 OFF돼요.**

{% hint style="info" %}
자동 충전 이용 중 문제가 발생하거나 문의 사항이 있으면 **\[**[**채널톡**](http://toss-business.channel.io/)**]으로 문의해 주세요.**
{% endhint %}

***

### 비즈머니 환불하기 <a href="#bizmoney-refund" id="bizmoney-refund"></a>

* 충전 후 사용하지 않은 **유상머니는 환불을 요청할 수 있어요.**
* 환불 요청은 접수 후 **영업일 기준 3일 안에 검토하고 처리해요.**
* 환불 완료(결제 취소 또는 입금)까지는 결제 수단에 따라 **영업일 기준 3\~5일 정도 소요될 수 있어요.**
  * 카드 결제의 경우, **결제일 기준 12개월 이내 건만 취소 가능해요.**
  * 12개월이 지난 경우 카드사 및 결제 정보에 따라 환불이 어려울 수 있어요.

<figure><img src="../.gitbook/assets/7. 환불요청.png" alt=""><figcaption></figcaption></figure>

* 비즈머니 환불 권한은 비즈니스 월렛 정책을 따라요. 자세한 내용은 [비즈니스 월렛 가이드](https://business-wallet.gitbook.io/guide/money/withdraw)를 참고하세요.
  * 환불 요청: 광고주센터에서는 계정장만 요청할 수 있어요.
  * 환불 계좌 등록, 변경: 계정장만 가능해요.
* **집행 중이거나 집행 완료된 광고의 비용이 모두 확정된 이후에만 환불을 요청할 수 있어요.**
* 유상머니는 충전한 순서대로 차감되며, **결제 수단과 소진 순서에 따라 환불 방식이 결정돼요.**

{% hint style="info" %}
비즈머니 충전 영수증은 토스페이먼츠 [결제내역 조회 ](https://consumer.tosspayments.com/payment-history)페이지에서 직접 조회 가능해요.
{% endhint %}
