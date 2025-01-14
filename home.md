## 🎑 CAPO - 포토 카드 거래 사이트

## 👥 참여 인원
백엔드 2명, 프론트 1명, 디자이너 1명

---

## 💡 프로젝트 목적 
포토카드 거래를 위한 온라인 플랫폼으로, 다양한 아이돌과 캐릭터의 포토카드를 손쉽게 거래할 수 있도록 안전한 거래 환경을 제공하는 거래 웹사이트

<br/>
## 사용언어 및 개발 환경 
Backend: Java, Spring Boot, Spring JPA <br/>
FrontEnd: NextJs, TypeScript, React <br/>
DataBase: RDS Mysql8.0, Elastic Cache(도입 예정) <br/>
DevOps 및 클라우드 : AWS EC2, AWS Bucket, Docker, docker-compose, Github Actions <br/>
개발 환경 : Intellij IDEA, VS Code, Docker <br/>
버전관리 시스템 : Git <br/>
기타 협업 환경 : Notion, Discord, Github Wiki 및 Issue <br/>

## 🔁 System 인프라 아키텍처
![image (1)](https://github.com/user-attachments/assets/3bbb7818-35cb-40c3-a5b1-4be03287049f)


## 📚 ERD
![스크린샷 2024-12-14 오후 4 09 35](https://github.com/user-attachments/assets/48b059b8-baaf-442f-99c1-d2d28a158444)


## 모델링

| 한글명 | 영문명 | 설명             |
| --- | --- |----------------|
| 인증메일 | authNumber | 이메일 인증번호 |
| 이메일 | userEmail | 인증 메일을 보내기 위한 이메일 |
| 유저 | user | 사이트에 회원 가입한 유저들 |
| 인증 | auth | 자기 자신인지 검증 |

### 인증 메일 
- `인증 메일`을 입력한 이메일로 보낼 수 있다.
- `이메일(userEmail)` 형식을 검증한다.
- 데이터베이스에 해당 `유저`가 중복되는지 검사한다.
- `인증` 시간 만료 5분으로 지정한다.  



### 회원 

| 한글명 | 영문명 | 설명             |
| --- | --- |----------------|
| 회원 | member | 사이트 회원         |
| 닉네임 | nickname | 회원 가입한 유저 닉네임  |
| 이메일 | useremail | 회원 가입한 유저 이메일  |
| 비밀번호 | password | 회원 가입한 유저 비밀번호 |
| 인증번호 | userNumber | 이메일 인증번호    |
| 메일 | mail | 유저한테 보내는 메일 |
| 아이디 | userId | 회원 가입한 유저 아이디 |
| 휴대폰 번호 | phoneNumber | 회원 가입한 유저 휴대폰 번호 |
| 클라이언트 | client | web 브라우저에서 보내는 요청 |
| 이메일 인증 | authMail | 이메일 인증 |

- 비회원은 `회원(member)` 가입할 수 있다.
- `닉네임(nickname)`은 비속어를 지정할 수 없다. 
- `이메일(useremail)`은 필수 작성한다.
- `비밀번호(password)` 영문 특수문자 숫자 형식 조합 8-16글자 아닌 경우 회원 가입할 수 없다.
- `비밀번호(password)` 두 개가 일치해야 회원가입이 가능하다.
- `이메일 인증(authMail)` 실패하는 경우 회원 가입할 수 없다. 
- `휴대폰 번호(phoneNumber)` 입력
- `아이디(userId)` 또는 `이메일(useremail)` 중복일 경우, 회원 가입은 불가능하다.
- `비밀번호(password)`, `아이디(userId)`가 `클라이언트(client)`가 올바른 요청을 한다면 로그인한다.
- `회원(member)`은 `비밀번호(password)`를 찾을 수 있다.
- `회원(member)`은 `아이디(userId)`를 찾을 수 있다.
- `회원(member)`은 로그인할 수 있다.
- `회원(member)`은 탈퇴할 수 있다.




### 프로필

| 한글명 | 영문명 | 설명                |
| --- | --- |-------------------|
| 회원 | member | 사이트 회원            |
| 닉네임 | nickname | 회원 가입한 유저 닉네임     |
| 이메일 | useremail | 회원 가입한 유저 이메일     |
| 비밀번호 | password | 회원 가입한 유저 비밀번호    |
| 썸네일 | thumbnail | 회원 가입한 유저 프로필 이미지 |
| 휴대폰 번호 | phoneNumber | 회원 가입한 유저 휴대폰 번호  |
| 인증번호 | userNumber | 이메일 인증번호          |
| 프로필 | profile | 회원 가입한 유저 정보들     |

- `회원(member)`은 `닉네임(nickname)` 중복 아닌 경우,  변경할 수 있다.   
- `회원(member)`은 `이메일(useremail)` `인증번호` 일치 and 중복된 이메일 없는 경우, 변경할 수 있다.  
- `회원(member)`은 `이메일(useremail)` `인증번호` 불일치 and 중복된 이메일 있는 경우, 변경할 수 없다.
- `회원(member)`은 `비밀번호(password)` 영문 특수문자 숫자 형식 조합 8-16글자 인 경우 변경할 수 있다.
- `회원(member)`은 `비밀번호(password)` 영문 특수문자 숫자 형식 조합 8-16글자 아닌 경우 변경할 수 없다.
- `회원(member)`은 `썸네일(thumnail)` 변경할 수 있다.
- `회원(member)`은 `휴대폰 번호(phoneNumber)` (xxx-xxxx-xxxx)형식이 아닌 경우, 변경할 수 없다.
- `회원(member)`은 `휴대폰 번호(phoneNumber)` (xxx-xxxx-xxxx)형식인 경우, 변경할 수 있다.
- `회원(member)`은 `프로필(profile)`조회할 수 있다.
- `회원(member)`은 `썸네일(thumbnail)` 이미지 형식일 경우, 변경할 수 있다.
- `회원(member)`은 `썸네일(thumbnail)` 이미지 형식이 아닌 경우, 변경할 수 없다.