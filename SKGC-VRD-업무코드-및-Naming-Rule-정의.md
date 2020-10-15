# 업무 분류 코드 정의
업무분류 | 업무분류코드 | 업무분류 영문명 | 업무명 | 업무 영문명 | 업무 Full Name
---|---|---|---|---|---
공통 업무 | CM | common |  |  | Common
 |  |  |  | 메뉴 | menu | Menu
 |  |  |  | 권한 | role | Role
 |  |  |  | 코드 | code | Code
 |  |  |  | 로그인 | login | Login
회원 | MB | member |  |  | Member
 |  |  |  | 회원가입 | register | Register
 |  |  |  | 나의 정보 | myinfo | My Information
 |  |  |  | 기술지원내역 | support | Support
 |  |  |  | 문의내역 | qna | Q&A
 |  |  |  | 참여정보 | join | Join
소개 | IN | introduce |  |  | Introduce
 |  |  |  | SKGC SV | sv | Social Value
 |  |  |  | SKGC R&D | rnd | R&D
 |  |  |  | 파트너사 | partner | Partner
제품 | PD | product |  |  | Product
 |  |  |  | 제품 검색 | search | Product Search
 |  |  |  | 오토소재 PP / POE | material | Auto PP / POE
Auto Info Center | AT | autoic |  |  | Auto Information Center
 |  |  |  | Auto산업 업체 정보 | company | Auto Industry Company
고객지원 | SP | support |  |  | (Customer) Support
 |  |  |  | 공지사항 | notice | Notice
 |  |  |  | FAQ | faq | FAQ
 |  |  |  | Q&A | qna | Q&A
 |  |  |  | 제품 Trouble Shooting | trbshoot | Product Trouble Shooting
Virtual R&D Lab | VR | vrdlab |  |  | Virtual R&D Lab
 |  |  |  | V R&D Lab 소개 | introduce | V R&D Lab Introduce
 |  |  |  | V R&D Lab 실행 | execution | V R&D Lab Execution
 |  |  |  | 개발 참여 정보 | devjoin | Development Join
 |  |  |  | V R&D Lab 관리자 모드 | admin | V R&D Lab Administrator
Admin | AD | admin |  |  | Administrator
 |  |  |  | 기업 관리 | company | Company
 |  |  |  | 가입자 관리 | member | Member
 |  |  |  | 모델 관리 | model | Model
 |  |  |  | 소재종류 관리 | material | Material Kind
 |  |  |  | 소재사 관리 | mtrcomp | Material Company
 |  |  |  | 소재 제품 관리 | product | Product
 |  |  |  | 물성 종류 관리 | property | Property Kind
 |  |  |  | 컨텐츠 관리 | content | Contents
Private Virtual R&D Lab | PV | pvrdlab |  |  | Virtual R&D Lab
 |  |  |  | 튜토리얼 | tutorial | Tutorial
 |  |  |  | Data 관리 | data | Data Management
 |  |  |  | 학습모델 관리 | model | Learning Model
 |  |  |  | 모델 시뮬레이션 | simulator | Model Simulation
R&D Note | RN | rndnote |  |  | 
 |  |  |  | Project 생성 | projgen | Project Generation
 |  |  |  | Project 관리 | projmng | Project Management

![SKGC-VRD_업무코드](https://user-images.githubusercontent.com/69924355/92468659-78e5a000-f20e-11ea-84ac-41fc7082f4fa.png)
# Frontend 소스 파일
## Views
* [업무분류영문명/업무영문명/] 폴더를 생성하고 그 하위 파일명은 full name으로 정의한다.
* 화면 URI와 일치
* _ex. views/support/faq/list.vue_
## Components
* [업무분류영문명/업무영문명/] 폴더를 생성하고 그 하위 파일명은 full name으로 정의한다.
* _ex. components/member/register/postNumber.vue_
## Store / api
* Backend API 서비스와 동일한 [업무분류영문명].service.js 와 같이 명명한다.
* _ex. store/api/faq.service.js_
## Store / modules
* [업무분류영문명]으로 폴더를 생성하고 그 하위에 파일명은 full name으로 정의한다.
* _ex. store/modules/support/auth/index.js_
# Backend 소스 파일
## Java Package
* com.skgc.vrd.[업무분류영문명] 으로 정의한다.
## Java Controller
* com.skgc.vrd.[업무분류영문명].controller 하위에 [업무영문명]+Controller.java로 정의한다.
* _ex. com.skgc.vrd.support.controller.FaqController.java_
## Java Service
* com.skgc.vrd.[업무분류영문명].service 하위에 [업무영문명]+Serv ice.java로 정의한다.
* _ex. com.skgc.vrd.support.service.FaqService.java_
## Java Model
* com.skgc.vrd.[업무분류영문명].model 하위에 [업무영문명]+VO.java로 정의한다.
* _ex. com.skgc.vrd.support.FaqVO.java_
## Java Mapper
* com.skgc.vrd.[업무분류영문명].mapper 하위에 [업무영문명]+Mapper.java로 정의한다.
* _ex. com.skgc.vrd.support.mapper.FaqMapper.java_
## Java Constant
* 상수 이름에는 CONSTANT_CASE를 사용 : 모든 문자는 대문자이며, 단어 사이는 밑줄로 구분한다. 일반적으로 명사 또는 명사구이다. 상수는 메서드에서 사용할 때 사이드 이펙트가 일어날 리 없는, 값이 변하지 않는 static final 필드이다.
* _ex. static final int MODEL_NO = 3;_
## Mybatis Mapper XML
* resources/mybatis/[업무분류영문명] 폴더를 생성하고 그 하위에 [업무영문명]-mapper.xml 로 정의한다.
* _ex. resources/mybatis/support/faq-mapper.xml_
## 주석
* Class(또는 인터페이스), 멤버 method, 멤버 변수의 주석으로는 자바DOC 주석 사용을 원칙으로 하고, method 안의 코드 설명 또는 로컬 변수의 주석으로는 일반적인 주석(단일라인, 멀티라인)의 사용을 원칙으로 한다.
