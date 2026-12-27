# 🏘️ 동네빌림 (DONGNE-BILLIM)

가까운 이웃끼리 필요한 물건을 빌리고 빌려주는 지역 기반 물품 공유·대여 플랫폼입니다.

> 물품 탐색과 대여 신청부터 거래 채팅, 결제, 반납 후 후기까지 이어지는 4인 팀 프로젝트입니다.

## ✨ 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트 | 동네빌림 (DONGNE-BILLIM) |
| 유형 | 지역 기반 물품 공유·대여 서비스 |
| 팀 | 4인 팀 프로젝트 |
| 기술 | Java, Spring Boot, Spring MVC, Spring Data JPA, Spring Security, Thymeleaf |
| DB | H2 |
| 외부 연동 | Toss Payments (결제), Kakao Daum (주소 검색) |
| 팀 저장소 | [동네빌림 · share-platform](https://github.com/CBY000724/share-platform) |

## 🧭 서비스 소개

회원 가입 시 Kakao Daum 우편번호 서비스로 주소를 검색하며, 회원은 필요한 물품을 찾아 대여를 신청하거나 본인의 물품을 등록해 이웃에게 빌려줄 수 있습니다. 대여자는 신청 내역과 진행 상태를 확인하고, 물품 소유자는 대여 신청을 검토해 승인하거나 대여 불가로 처리합니다. 승인된 거래에서는 양쪽 사용자가 채팅으로 일정을 조율하고, 대여자는 결제 및 반납 과정을 진행할 수 있습니다.

## 🖼️ 대표 화면

아래 이미지는 로컬에서 실행 중인 서비스를 직접 캡처한 화면입니다. 화면에 보이는 회원과 거래 내용은 프로젝트의 데모 데이터입니다.

| 화면 | 파일명 |
|---|---|
| 메인 | `home.png` |
| 물품 목록 | `items.png` |
| 대여 신청 | `rental-request.png` |
| 대여 목록 | `rentals.png` |
| 후기 목록 | `reviews.png` |

모든 이미지는 `docs/images/`에 저장했습니다.

<table>
  <tbody>
    <tr>
      <td colspan="2">
        <p><strong>메인 화면</strong></p>
        <img src="docs/images/home.png" alt="동네빌림 메인 화면" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <p><strong>물품 목록</strong></p>
        <img src="docs/images/items.png" alt="동네빌림 물품 목록" width="100%" />
      </td>
      <td width="50%" valign="top">
        <p><strong>대여 신청</strong></p>
        <img src="docs/images/rental-request.png" alt="동네빌림 대여 신청" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <p><strong>대여 목록</strong></p>
        <img src="docs/images/rentals.png" alt="동네빌림 대여 목록" width="100%" />
      </td>
      <td width="50%" valign="top">
        <p><strong>후기 목록</strong></p>
        <img src="docs/images/reviews.png" alt="내가 작성한 후기 목록" width="100%" />
      </td>
    </tr>
  </tbody>
</table>

## 🧩 주요 기능 및 담당 구분

| 영역 | 주요 기능 | 담당 |
|---|---|---|
| 회원 | 가입·로그인·프로필·주소 검색 | 팀장·회원 관리·관리자·주소 |
| 물품 | 등록·수정·삭제·카테고리 목록·검색 | 팀원·물품 관리 |
| 대여 | 신청·수정·취소·대여자·소유자 내역·상태·기간 필터·승인·대여 불가·반납 | **[본인 담당](https://github.com/CBY000724/share-platform/tree/feature/rental)** |
| 채팅 | 참여자 권한·상태별 제한·메시지 저장·조회·3초 갱신 | **[본인 담당](https://github.com/CBY000724/share-platform/tree/feature/rental)** |
| 결제 | Toss Payments 결제·서버 승인 확인·결과 반영 | 팀원·리뷰·찜·결제 |
| 찜 | 찜한 물품 등록·해제·조회 | 팀원·리뷰·찜·결제 |
| 후기 | 후기 조회·작성·수정·삭제 | 팀원·리뷰·찜·결제 |
| 관리자 | 회원 관리 | 팀장·회원 관리·관리자·주소 |

## 🔄 대여 서비스 흐름

| 단계 | 과정 | 처리 |
|---:|---|---|
| 1 | 탐색 | 카테고리와 목록에서 물품 선택 |
| 2 | 신청 | 대여 기간과 신청 내용 입력 |
| 3 | 검토 | 소유자가 승인하거나 대여 불가 처리 |
| 4 | 거래 | Toss Payments 결제, 대여자와 소유자가 채팅으로 일정 조율 |
| 5 | 반납·후기 | 반납 처리 후 완료된 대여에 후기 작성 |

## 🛠️ 기술 구성

| 구분 | 기술 |
|---|---|
| 언어 | Java |
| Backend | Spring Boot, Spring MVC, Spring Data JPA, Spring Security |
| View | Thymeleaf |
| Frontend | JavaScript, CSS |
| Database | H2 |
| 결제 API | Toss Payments |
| 주소 검색 API | Kakao Daum 우편번호 서비스 |

## 👤 개인 담당 기능 상세

대여 관리와 거래 채팅의 상세 구현 과정, 설계 이유 및 트러블슈팅은 Notion 문서로 분리해 정리합니다.
- [동네빌림/share-platform 팀 저장소/대여 관리 브랜치](https://github.com/CBY000724/share-platform/tree/feature/rental)
- [동네빌림/대여 관리 개인 저장소](https://github.com/DIDI-422/DONGNE-BILLIM)
- [담당 영역 Notion](https://app.notion.com/p/DONGNE-BILLIM-43ff2aca4cb1804e8f61cc86753f3082?source=copy_link)

## 🔗 팀 프로젝트 원본 저장소

이 저장소는 동네빌림 서비스를 소개하는 포트폴리오 저장소입니다. 팀 공동 작업 원본 코드는 아래 저장소에서 확인할 수 있습니다.

- [동네빌림/share-platform 팀 저장소](https://github.com/CBY000724/share-platform)
