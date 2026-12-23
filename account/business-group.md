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

# 비즈니스 그룹 생성·운영

비즈니스 그룹은 광고비 정산과 세금계산서 발행의 기준이 되는 단위예요. 이 문서에서는 비즈니스 그룹의 개념부터 만들기, 참여하기, 구성원과 권한 관리까지 안내해요.

## 비즈니스 그룹이란? <a href="#business-group-overview" id="business-group-overview"></a>

비즈니스 그룹은 토스애즈에서 광고를 집행하기 위해 생성하는 사업자 단위의 개념이에요.

<figure><img src="../.gitbook/assets/image (27) (1).png" alt=""><figcaption></figcaption></figure>

* **하나의 사업자 번호로 여러 개의 비즈니스 그룹을 만들 수 있어요.**
* 하나의 비즈니스 그룹은 동일한 정산 정보를 공유해요.
* 비즈니스 그룹의 그룹장이 되면 [하위 광고계정](ad-account/)을 만들고 관리할 수 있어요.

<mark style="color:$primary;">※ 비즈니스 그룹 생성 시 입력한 사업자 등록번호를 기준으로 광고비 정산과 세금계산서 발행이 진행되므로, 비즈니스 그룹을 생성할 때는 신중히 결정해주세요.</mark>

토스애즈에서 광고를 집행하기 위한 최소 단위는 광고계정이에요. 비즈니스 그룹에만 소속되어 있고 하위 광고계정이 없으면 광고를 집행할 수 없어요. 광고를 시작하는 경로는 다음 세 가지예요.

* 비즈니스 그룹을 새롭게 만들고, 하위에 광고계정 만들기
* 기존에 존재하던 비즈니스 그룹에 초대되어, 하위에 광고계정 만들기
* 기존에 존재하던 광고계정에 초대받기

**2024년 12월 23일** 이전에 생성된 기존 광고계정에는 비즈니스 그룹이 자동으로 생성돼요.

* 사업자 정보에 따라 비즈니스 그룹장 임명 방식이 달라져요.
  * 개인·법인 사업자는 광고계정의 최초 생성자가 비즈니스 그룹의 그룹장으로 임명돼요.
  * 광고 대행사는 에이전시 대시보드 접근 권한이 있는 계정이 그룹장으로 임명돼요.
* 그룹장 권한이 필요하면 [채널톡](http://toss-business.channel.io/)으로 문의해주세요. 경우에 따라 위임장 제출이 필요할 수 있어요

### 권한 구분 <a href="#roles" id="roles"></a>

비즈니스 그룹의 권한은 **그룹장**과 **구성원**으로 구분돼요. 구성원은 기본 권한을 가지고, 추가 권한이 필요하면 그룹장에게 권한을 요청해요. 그룹장은 구성원을 관리하고 권한 부여 요청을 검토하고 처리할 수 있어요.

| 구분  | 할 수 있는 일                                                                                                                                                                                                 |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 그룹장 | <ul><li><p>그룹의 신규 구성원·그룹장 관리 및 권한 부여</p><ul><li>구성원 추가 및 초대</li><li>구성원 권한 부여 및 수정</li><li>구성원의 권한 요청 승인·거절</li></ul></li><li>에이전시 대시보드로 사업자 정보와 광고계정 집행 현황 조회</li><li>구성원이 새롭게 신청한 광고계정 생성 승인</li></ul> |
| 구성원 | <p><strong>기본 권한</strong></p><ul><li>비즈니스 그룹 떠나기</li><li>광고계정 생성 요청</li><li>비즈니스 그룹 내 구성원 조회</li></ul><p><strong>추가 요청 가능 권한</strong></p><ul><li>대시보드 조회</li><li>정산 정보 조회</li></ul>                      |

* 기본 권한 외에 추가 권한이 필요하면 그룹장에게 **권한 요청**으로 추가 권한을 신청할 수 있어요.
* 그룹장이라도 생성된 각 광고계정의 계정장 초대가 없다면 광고계정에 접근할 수 없어요. 각 광고계정의 계정장을 통해 별도의 권한을 받아야 해요.

## 비즈니스 그룹 만들기 <a href="#create-business-group" id="create-business-group"></a>

{% stepper %}
{% step %}
### 비즈니스 그룹 만들기를 클릭해주세요 <a href="#step-click-create" id="step-click-create"></a>

<figure><img src="../.gitbook/assets/01_비즈니스 그룹 만들기 (2).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 생성할 비즈니스 그룹의 사업자 등록번호를 입력해주세요 <a href="#step-business-number" id="step-business-number"></a>

<figure><img src="../.gitbook/assets/02_비즈니스 그룹 사업자번호 입력 (1).png" alt=""><figcaption></figcaption></figure>

* 입력한 사업자 등록번호를 기준으로 **광고비 정산**과 **세금계산서 발행**이 진행돼요.
  * 한 번 입력한 사업자 등록번호는 수정할 수 없어요. 여러 개의 비즈니스 그룹을 만들어 운영한다면 정산까지 고려해 입력해주세요.
* **휴업, 폐업** 상태의 사업자로는 비즈니스 그룹을 만들 수 없어요.
{% endstep %}

{% step %}
### 사업자 등록번호로 비즈니스 그룹을 만들어주세요 <a href="#step-create-by-number" id="step-create-by-number"></a>

* 입력한 사업자 등록번호를 기준으로 이미 존재하는 비즈니스 그룹 목록을 확인할 수 있어요.
* 동일한 사업자 등록번호를 사용해 새로운 비즈니스 그룹을 만들려면 **\[새로 만들기]**&#xB97C; 눌러주세요.
  * 기존에 만들어진 비즈니스 그룹에 참여하고 싶다면 새로 만들지 않고 아래의 [비즈니스 그룹 참여 방법](business-group.md#member-request-join)을 확인해주세요.

<figure><img src="../.gitbook/assets/03_비즈니스 그룹 생성 (2).png" alt=""><figcaption></figcaption></figure>

* 비즈니스 그룹 이름을 입력한 뒤, \[확인] 버튼을 선택해주세요.

<figure><img src="../.gitbook/assets/04_비즈니스 그룹 정보 입력.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 토스애즈 약관에 동의해주세요 <a href="#step-agree-terms" id="step-agree-terms"></a>

필요 서류도 함께 확인해주세요.

<figure><img src="../.gitbook/assets/05_약관 동의 · 필요 서류 안내.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 대표자 직접 신청 여부와 대표 유형을 선택해주세요 <a href="#step-representative-type" id="step-representative-type"></a>

<figure><img src="../.gitbook/assets/06_대표자 직접 신청 여부 (1).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 사업자 등록증을 올려주세요 <a href="#step-upload-registration" id="step-upload-registration"></a>

<figure><img src="../.gitbook/assets/08_사업자등록증 업로드.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 사업자 정보를 확인해주세요 <a href="#step-check-business-info" id="step-check-business-info"></a>

사업자 정보가 실제와 다르면 \[수정하기] 버튼을 선택해 직접 내용을 수정해주세요.

<figure><img src="../.gitbook/assets/08_사업자등록증에서 가져온 정보 확인 (1).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 대리인 신청 또는 공동대표일 경우, 위임장과 인감증명서를 올려주세요 <a href="#step-power-of-attorney" id="step-power-of-attorney"></a>

\[양식 다운로드] 버튼을 눌러 위임장 양식을 다운로드해주세요. 위임장 양식에 맞춰 내용을 입력하고 인감증명서와 함께 제출해주세요.

<figure><img src="../.gitbook/assets/09_위임장·인감증명서 (대리인 신청·공동대표일 때만 제출).png" alt=""><figcaption></figcaption></figure>

{% file src="../.gitbook/assets/TossAds_광고 위임장 (1).docx" %}
{% endstep %}

{% step %}
### 계좌 정보를 입력해주세요 <a href="#step-bank-account" id="step-bank-account"></a>

정산 및 세금계산서에 사용돼요.

<figure><img src="../.gitbook/assets/10_정산 계좌 · 통장 사본.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 정산 담당자 정보를 입력해주세요 <a href="#step-billing-contact" id="step-billing-contact"></a>

정산 담당자의 이름과 이메일을 입력해주세요. 입력한 이메일은 세금계산서 발행 이메일의 처음 값으로 등록돼요. 이후에는 \[관리] > \[세금계산서]에서 바꿀 수 있어요.

<figure><img src="../.gitbook/assets/11_정산 담당자 정보 (1).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### 에이전시 여부를 선택해주세요 <a href="#step-agency" id="step-agency"></a>

에이전시(대행사)인지 선택해주세요. 에이전시라면 토스 광고팀과의 수수료 협의 여부를 함께 선택하고, 협의가 필요한 경우 토스애즈에서 연락드려요.

* 자사 브랜드를 직접 광고한다면 **아니요**를 눌러주세요.
* 에이전시(광고 대행사)라면 **네**를 눌러주세요.
  * 별도로 에이전시로 신청하지 않으면 업무제휴계약 체결과 수수료 협의가 어려워요.
* 이미 가입된 사업자 정보를 가진 비즈니스 그룹은 최초 가입 정보와 같은 **에이전시 여부**가 자동으로 선택돼요.

<figure><img src="../.gitbook/assets/12_에이전시 여부.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**광고 대행사이신가요?**

광고 대행을 목적으로 광고계정을 만들고 대행 수수료를 지급받으려면 아래 내용을 확인해주세요.

**\[토스애즈 광고 대행]**

광고 대행으로 수수료를 받으려면 먼저 토스와 업무제휴계약을 체결해야 해요. 수수료율과 지급 방법은 [대행수수료 정산](../billing/settlement/agency.md#agency-commission-settlement)에서 확인할 수 있어요.

광고대행사가 대행 수수료를 받으려면 아래 조건을 모두 갖춰야 해요. 조건을 갖춘 대행사에는 사전에 협의한 수수료를 지급해요.

1. 토스와 사전에 협의해 광고 등 업무제휴계약을 맺은 상태여야 해요.
2. 대행사는 사업자등록 상 '광고대행업' 종목이 포함된 곳이어야 해요.
3. 수수료 지급 대상은 광고대행사가 아닌 광고주의 광고여야 해요. 대행사가 광고주를 대신해 광고 신청, 운영, 정산 업무를 진행하는 광고만 해당해요.

위 조건에 해당하신다면, [adsbiz.team@toss.im](mailto:adsbiz.team@toss.im) 으로 대행 계약 체결 요청 메일을 발송해주세요.
{% endhint %}
{% endstep %}

{% step %}
### 비즈니스 그룹 신청 완료 <a href="#request-complete" id="request-complete"></a>

신청한 비즈니스 그룹은 영업일 기준 최대 **1\~2일 이내**에 확인하고, **이메일**로 승인 또는 반려 결과를 안내드려요.

<figure><img src="../.gitbook/assets/13_신청 완료.png" alt=""><figcaption></figcaption></figure>

심사가 반려되면 반려 사유를 확인하고 \[다시 제출하기]로 재신청할 수 있어요. 재제출 시 기존 그룹이 유지되고 새 그룹이 만들어지지 않아요.

<figure><img src="../.gitbook/assets/14_반려 시 다시 제출하기 (1).png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

## 비즈니스 그룹 운영하기 <a href="#manage-business-group" id="manage-business-group"></a>

### 비즈니스 그룹에 참여 및 초대하기 <a href="#business-group-members" id="business-group-members"></a>

보통은 회사나 팀에서 **이미 비즈니스 그룹을 만들어둔 경우**가 많아요. 이때 광고를 집행하려면 먼저 **그 비즈니스 그룹에 참여**해야 해요. 참여 방법은 두 가지예요.

#### 구성원이 비즈니스 그룹에 참여 요청하기 <a href="#member-request-join" id="member-request-join"></a>

토스애즈에 가입한 구성원은 **토스애즈 로그인 > 사업자 등록번호 입력 > 참여할 비즈니스 그룹 오른쪽의 \[참여하기]** 버튼으로 비즈니스 그룹에 참여 요청을 할 수 있어요.

요청 후 그룹장이 승인하면 비즈니스 그룹에 참여하게 돼요. 참여 결과는 가입한 **이메일**과 토스애즈 상단의 **알림 창**으로 안내해드려요.

아래 이미지를 참고해 비즈니스 그룹에 참여 요청해 주세요.

<figure><img src="../.gitbook/assets/비즈니스 그룹 참여 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/02_비즈니스 그룹 사업자번호 입력 (2).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/비즈니스 그룹 참여 요청 선택.png" alt=""><figcaption></figcaption></figure>

#### 그룹장이 비즈니스 그룹에 구성원 초대하기 <a href="#owner-invite-member" id="owner-invite-member"></a>

**그룹장 권한**을 가진 구성원은 비즈니스 그룹에 **구성원**을 초대할 수 있어요.

토스애즈 로그인 후 **내 비즈니스 그룹 탭 > 구성원을 초대할 비즈니스 그룹 선택 > 그룹 구성원 탭 > 우측 상단 초대하기 > 초대할 구성원의 토스애즈 ID 입력 > 권한 선택**으로 구성원을 그룹에 추가해주세요.

아래 이미지를 참고해 비즈니스 그룹에 구성원을 초대해주세요.

<figure><img src="../.gitbook/assets/image (43) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (44) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (45) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (46) (1).png" alt=""><figcaption></figcaption></figure>

### 대시보드 확인하기 <a href="#dashboard" id="dashboard"></a>

그룹장은 그룹 대시보드에서 비즈니스 그룹에 속한 전체 광고계정 정보와 광고계정별 통합 소진 금액 등을 확인할 수 있어요.

<figure><img src="../.gitbook/assets/image (47) (1).png" alt=""><figcaption></figcaption></figure>

### 구성원 요청 승인 하기 <a href="#approve-member" id="approve-member"></a>

<figure><img src="../.gitbook/assets/image (50) (1).png" alt=""><figcaption></figcaption></figure>

그룹장은 구성원이 요청한 광고계정 생성이나, 열람 권한을 승인할수 있어요.

* 그룹원의 권한 요청은 **메일** 또는 **토스애즈 > 그룹 관리 > 승인 요청** 메뉴에서 확인할 수 있어요.
* 그룹원이 요청한 권한이 승인되면, 해당 그룹원은 토스애즈 내부의 **알림 메뉴**에서 승인 결과를 확인할 수 있어요.

구성원이 아래 작업을 하려면 그룹장에게 요청해야 해요.

* [광고계정 만들기](ad-account/)
  * 광고계정의 정산 방법을 ‘후불’로 변경하고 싶다면, [채널톡](http://toss-business.channel.io/)을 통해 문의 부탁드려요. (협의된 대행사 대상)
* 비즈니스 그룹 대시보드 조회하기
* 비즈니스 그룹 정산 정보 조회하기

### **구성원 권한 수정하기** <a href="#edit-member-role" id="edit-member-role"></a>

* 그룹 구성원 탭에서 비즈니스 그룹 내 모든 구성원 목록을 확인할 수 있어요.
* 구성원이 보유하고 있는 권한을 **조회**하거나 구성원이 요청하지 않았더라도 필요에 따라 권한을 **수정**할 수 있어요.

<figure><img src="../.gitbook/assets/image (49) (1).png" alt=""><figcaption></figcaption></figure>
