# 🏘️ 동네빌림 (DONGNE-BILLIM)

가까운 이웃끼리 필요한 물건을 빌리고 빌려주는 지역 기반 물품 공유·대여 플랫폼입니다.

> 물품 탐색과 대여 신청부터 거래 채팅, 결제, 반납 후 후기까지 이어지는 4인 팀 프로젝트입니다.

## ✨ 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 동네빌림 (DONGNE-BILLIM) |
| 프로젝트 유형 | 지역 기반 물품 공유·대여 서비스 |
| 팀 구성 | 4인 팀 프로젝트 |
| 개발 스택 | Java, Spring Boot, Spring MVC, Spring Data JPA, Spring Security, Thymeleaf |
| 데이터베이스 | H2 |
| 외부 연동 | Toss Payments (결제), Kakao Daum 우편번호 서비스 (주소 검색) |
| 팀 저장소 | [share-platform · develop](https://github.com/CBY000724/share-platform/tree/develop) |

## 🧭 서비스 소개

회원 가입 시 Kakao Daum 우편번호 서비스로 주소를 검색하며, 현재는 인천광역시 부평구 부평동 주소만 가입할 수 있습니다. 회원은 필요한 물품을 찾아 대여를 신청하거나 본인의 물품을 등록해 이웃에게 빌려줄 수 있습니다. 대여자는 신청 내역과 진행 상태를 확인하고, 물품 소유자는 대여 신청을 검토해 승인하거나 대여 불가로 처리합니다. 승인된 거래에서는 양쪽 사용자가 채팅으로 일정을 조율하고, 대여자는 결제 및 반납 과정을 진행할 수 있습니다.

## 🖼️ 대표 화면

아래 이미지는 로컬에서 실행 중인 서비스를 직접 캡처한 화면입니다. 화면에 보이는 회원과 거래 내용은 프로젝트의 데모 데이터입니다.

| 화면 | 이미지 파일 | 확인할 수 있는 내용 |
|---|---|---|
| 메인 화면 | `docs/images/home.png` | 카테고리 탐색, 검색, 새로 올라온 물품 |
| 물품 목록 | `docs/images/items.png` | 카테고리별 물품 카드와 대여료 |
| 대여 신청 | `docs/images/rental-request.png` | 대여 기간, 예상 금액, 신청 내용 입력 |
| 대여 목록 | `docs/images/rentals.png` | 신청 상태와 기간·금액, 상태 및 기간 필터 |
| 후기 목록 | `docs/images/reviews.png` | 내가 작성한 후기와 평점 |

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

| 기능 영역 | 주요 기능 | 담당 구분 |
|---|---|---|
| 회원 | 회원가입, 로그인, 프로필 관리, 주소 검색 및 부평동 주소 확인 | 팀 프로젝트 |
| 물품 | 물품 등록·수정·삭제, 카테고리별 목록 및 검색 | 팀 프로젝트 |
| 대여 관리 | 대여 신청·수정·취소, 대여자·소유자별 내역, 상태·기간 필터, 승인·대여 불가·반납 처리 | **본인 담당** |
| 거래 채팅 | 대여 참여자 권한 확인, 대여 상태에 따른 채팅 제한, 메시지 저장·조회 및 3초 간격 갱신 | **본인 담당** |
| 결제 | Toss Payments 결제 연동, 서버 승인 확인 및 결과 반영 | 리뷰·결제 담당 팀원 |
| 찜 및 리뷰 | 물품 찜, 후기 목록 조회와 작성·수정·삭제 | 리뷰·결제 담당 팀원 및 팀 프로젝트 |
| 관리자 | 회원 관리 및 관리자 기능 | 팀 프로젝트 |

## 🔄 대여 서비스 흐름

| 단계 | 사용자 동작 | 서비스 처리 |
|---:|---|---|
| 1 | 물품 탐색 | 카테고리와 목록에서 대여할 물품을 찾습니다. |
| 2 | 대여 신청 | 대여 기간과 신청 내용을 입력합니다. |
| 3 | 신청 검토 | 물품 소유자가 신청을 승인하거나 대여 불가로 처리합니다. |
| 4 | 거래 진행 | 승인된 대여에서 Toss Payments 결제를 진행하고, 대여자와 소유자는 채팅으로 거래를 조율합니다. |
| 5 | 반납 및 후기 | 거래를 마친 뒤 반납 상태를 관리하고, 완료된 대여에 후기를 남길 수 있습니다. |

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

## 🔗 팀 프로젝트 원본 저장소

이 저장소는 동네빌림 서비스를 소개하는 포트폴리오 저장소입니다. 팀 공동 작업 원본 코드는 아래 저장소에서 확인할 수 있습니다.

- [CBY000724/share-platform · develop 브랜치](https://github.com/CBY000724/share-platform/tree/develop)
