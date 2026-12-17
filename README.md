# SPRING PLUS
Level. 1
=
- [1. @Transactional의 이해](#transactional의-이해)
- [2. JWT의 이해](#jwt의-이해)
- [3. JPA의 이해](#jpa의-이해)
- [4. 컨트롤러 테스트의 이해](#컨트롤러-테스트의-이해)
- [5. AOP의 이해](#aop의-이해)
---

## @Transactional의 이해

### 문제 상황
할 일 저장 API(POST /todos) 호출 시 JpaSystemException: could not execute statement [Connection is read-only. Queries leading to data modification are not allowed]가 발생하며 INSERT INTO todos 쿼리가 실행되지 않음

### 원인
클래스 또는 서비스·메서드 레벨에 @Transactional(readOnly = true)가 적용된 상태에서 쓰기(INSERT) 쿼리를 실행해 DB 커넥션이 읽기 전용으로 제한됨

### 해결
![](https://velog.velcdn.com/images/luke1495/post/a5fa05fe-11a4-4193-86cb-c5bd8c93be58/image.png)
saveTodo에 @Transactional을 적용해 읽기 전용 제약 없이 쓰기 트랜잭션이 열리도록 변경

---

## JWT의 이해

### 문제 상황
User 엔티티 및 테이블에 중복 가능한 nickname 컬럼을 추가해야 하며, 프론트엔드에서 JWT 토큰을 파싱해 사용자 닉네임을 화면에 표시할 수 있어야함

### 원인
기존 사용자 정보 및 JWT 클레임 구조에 nickname 필드가 없어 토큰에서 닉네임을 꺼낼 수 없음

### 해결

![](https://velog.velcdn.com/images/luke1495/post/6b0a8a06-d9e8-4c5f-9477-0aa70c80ab7f/image.png)

User에 중복 허용 nickname 컬럼을 추가하고, JWT 발급 시 클레임에 nickname을 포함하도록 구성

---

## JPA의 이해

### 문제 상황
할 일 목록 조회(GET /todos)에서 weather 조건과 수정일 기준 시작/끝 기간 조건이 각각 있을 수도, 없을 수도 있는 동적/선택적 검색 요구사항이 발생

### 원인
고정된 파라미터나 단일 쿼리만으로는 weather 또는 기간 시작·종료 값의 존재 여부에 따른 조합을 유연하게 처리하기 어려움

### 해결

![](https://velog.velcdn.com/images/luke1495/post/b9ec924c-01eb-4f9f-80e4-486ec5c27a57/image.png)

![](https://velog.velcdn.com/images/luke1495/post/9e8b2f41-c1ca-4a51-84bc-21db842d7db9/image.png)
요구사항에 맞춰 JPQL을 사용하고, 쿼리 메서드명은 간결하게 유지하면서 weather 및 수정일 기간 조건의 유무에 따라 조회되도록 구현

---

## 컨트롤러 테스트의 이해

### 문제 상황
TodoControllerTest.todo_단건_조회_시_todo가_존재하지_않아_예외가_발생한다() 테스트에서 todoService.getTodo(todoId)가 InvalidRequestException("Todo not found")를 던지도록 설정했음에도 AssertionError가 발생하며 테스트가 실패

### 원인
예외가 발생해 에러 응답(상태 코드/바디)이 내려가는 상황인데, 테스트 검증부에서 status().isOk() 및 HttpStatus.OK(200) 기준으로 단언하고 있어 불일치 발생

### 해결
![](https://velog.velcdn.com/images/luke1495/post/ea68d0a5-4cfb-4469-b321-cc0db52fc308/image.png)

InvalidRequestException 발생 시 애플리케이션이 실제로 반환하는 상태 코드 및 응답 본문(status, code, message)과 일치하도록 테스트 단언을 수정

---

## AOP의 이해

### 문제 상황
AdminAccessLoggingAspect가 UserController.getUser(..) 실행 후(@After) 동작하도록 되어 있어, 실제 요구사항인 UserAdminController.changeUserRole() 실행 전 로깅이 수행되지 않음

### 원인
포인트컷 대상 클래스·메서드(UserController.getUser)와 어드바이스 시점(@After)이 요구사항(UserAdminController.changeUserRole, 실행 전)과 다름

### 해결
![](https://velog.velcdn.com/images/luke1495/post/4cf7f1ea-2adf-4abe-bb30-d15f6956ebf0/image.png)
UserAdminController.changeUserRole(..) 메서드 호출 직전에 실행되도록 포인트컷과 어드바이스를 수정

---