# 업무별 코드 정의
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
