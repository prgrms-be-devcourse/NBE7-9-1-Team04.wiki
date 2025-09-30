# A3O2
Programmers 데브코스 7기 9회차 1차 프로젝트
<br/>
오혜승, 강휘윤, 박종수, 윤예지, 최병준 
## 링크
- [WBS 링크](https://www.notion.so/WBS-2769d0051b9980a389acd363f545408d?source=copy_link)

## 메뉴 도메인

### 메뉴 엔티티 생성
- ERD를 기반으로 엔티티를 작성했습니다.  
- **Menu** 엔티티는 이름, 가격, 설명, 이미지 URL, 품절 여부(**isSoldOut**) 속성을 가집니다.  
- 공통 속성(**id**, 생성일, 수정일)은 **BaseEntity**를 상속받아 관리합니다.  

### 메뉴 조회
- 사용자: 품절 메뉴는 **회색 처리 + 품절 뱃지**로 표시되어 주문 불가  
- 관리자: 전체 메뉴를 조회 가능하며, 수정/삭제/품절 토글 UI 제공  

### 메뉴 추가
- 관리자가 새로운 메뉴를 등록할 수 있습니다.  
- 입력값은 DTO(**MenuAddRequest**)를 통해 검증하고 **@Valid**로 유효성 체크  
- **POST /api/admin/menus** 호출 후 리스트에 즉시 반영  

### 메뉴 수정
- 기존 메뉴의 이름, 가격, 설명, 이미지, 품절 상태 수정 가능  
- **PUT /api/admin/menus/{menuId}** 사용  
- **EditMenuForm**을 통해 입력받아 상태 업데이트

### 📌 품절 처리 (isSoldOut 토글)
- 불필요한 전체 데이터 전송을 줄이기 위해 **PATCH** 매핑 사용  
- **PATCH /api/admin/menus/{id}/isSoldOut**  
- 토글 버튼으로 UI 반영 (**isSoldOut = true → 회색**, **false → 초록**)  

### 📌 메뉴 삭제
- 관리자는 필요 시 메뉴를 삭제할 수 있습니다.  
- **DELETE /api/admin/menus/{menuId}** 호출 후 즉시 리스트에서 제거  

### 📌 권한 검증
- 관리자는 **user.level == 0** 조건을 만족해야 CRUD 수행 가능  
- 일반 사용자는 단순 조회만 허용  


## 기술스택
<div align-left>
<img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=java&logoColor=white">
<img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white">
<img src="https://img.shields.io/badge/git-F05032?style=for-the-badge&logo=git&logoColor=white">
<img src="https://img.shields.io/badge/gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white">
  <img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=next.js&logoColor=white">
</div>

