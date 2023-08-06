# Interceptor활용 회원 세션검사

## 📌 구현 내용
Interceptor를 사용하여 관리자페이지나 마이페이지, 게시글 작성 페이지와 같은 화면에 접속하기 전에 request검사를 하여 회원상태에 따른 분기처리를 하였다.

### 구현 코드

<details>
<summary>InterceptorConfig.java<a href="https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/config/InterceptorConfig.java"> 코드로 이동</a></summary>

```java

package com.example.happypetsday.config;

import com.example.happypetsday.interceptor.AdminInterceptor;
import com.example.happypetsday.interceptor.LoginInterceptor;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@RequiredArgsConstructor
public class InterceptorConfig implements WebMvcConfigurer {
    private final LoginInterceptor loginInterceptor;
    private final AdminInterceptor adminInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
//        일반 회원 세션 확인
        registry.addInterceptor(loginInterceptor)
                .addPathPatterns("/myPage/**") //해당 url로 시작하는 모든 경로
//             .addPathPatterns("/세션 검사를 할 url")
                .addPathPatterns("/stroll/write") //검사할 페이지를 지정
                .addPathPatterns("/sitter/apply")
                .addPathPatterns("/stroll/modify");
//        관리자 여부 확인
        registry.addInterceptor(adminInterceptor)
                .addPathPatterns("/admin/**");
    }
}

```


</details>


<details>
<summary>AdminInterceptor.java<a href="https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/interceptor/AdminInterceptor.java"> 코드로 이동</a></summary>

```java

package com.example.happypetsday.interceptor;

import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@Component
public class AdminInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        Object userNumber = request.getSession().getAttribute("userNumber");
        Object adminNumber = request.getSession().getAttribute("adminNumber");

        if (userNumber == null) {
            response.sendRedirect("/user/login");
            return false;
        } else if (adminNumber == null) {
            response.sendRedirect("/");
            return false;
        }
        return true;
    }
}

```

</details>

<details>
<summary>LoginInterceptor.java<a href="https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/interceptor/LoginInterceptor.java"> 코드로 이동</a></summary>

```java

package com.example.happypetsday.interceptor;

import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@Component
public class LoginInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        Object userNumber = request.getSession().getAttribute("userNumber");

        if (userNumber == null) {
            response.sendRedirect("/user/login");
            return false;
        }

        return true;
    }
}

```

</details>

---

해당 기능 구현 후 회원검사를 해야하는 페이지가 있는 팀원을 위해 Readme파일에 간단하게 사용방법을 올렸다.     
  [Interceptor사용안내 Readme(commit)](https://github.com/gimdaeyeon/happy-pets-day/commit/51fc573e5e13896cdae388a915ac036303e41f80)









