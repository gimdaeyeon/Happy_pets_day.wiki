# AOP활용 실행속도 측정 어노테이션

## 📌구현내용




<details>
<summary>LoggingPointCut.java<a href="https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/aspect/annotation/LoggingPointCut.java"> 코드로 이동</a></summary>

```java

package com.example.happypetsday.aspect.annotation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LoggingPointCut {
}

```

</details>

<details>
<summary>LoggingAspect.java<a href="https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/aspect/LoggingAspect.java"> 코드로 이동</a></summary>


```java

package com.example.happypetsday.aspect;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;


@Component
@Aspect
@Slf4j
public class LoggingAspect {

    @Around("@annotation(com.example.happypetsday.aspect.annotation.LoggingPointCut)")
    public Object logAround(ProceedingJoinPoint proceedingJoinPoint) {
        long startTime = System.nanoTime(); // 메소드 실행 전 시간 측정
        Object obj = null;
        try {
            obj = proceedingJoinPoint.proceed();
        } catch (Throwable throwable) {
            throwable.printStackTrace();
        }
        long endTime = System.nanoTime(); // 메소드 실행 후 시간 측정
        // 클래스 이름과 메소드 이름, 실행 시간을 로깅
        log.info("************************************");
        log.info(proceedingJoinPoint.getSignature().getDeclaringTypeName() + "."
                + proceedingJoinPoint.getSignature().getName() + " executed in " + ((endTime - startTime) / 1000000) + "ms");
        log.info("************************************");

        return obj;
    }


}

```

</details>

![AOP](https://file.notion.so/f/s/f7ee2367-dfc9-47ec-bfb0-40d5eb2419d9/Untitled.png?id=1b60e89e-5048-4883-b74a-a4cb1a399fa4&table=block&spaceId=922ca3ea-469b-45a5-acae-07669690df71&expirationTimestamp=1691452800000&signature=H_s0KKlBDm6-xjNBWi3_4okutF7M5aQfWHr1YgpPJcA&downloadName=Untitled.png)

---

AOP를 활용하여 특정 메소드의 실행속도를 측정할 수 있게 만들었다. 

해당 기능은 AOP에 대한 개념을 이해하기 위해서 만들었다.

처음에 AOP기능을 넣으려고 할 때에는 회원상태검사를 하고 팀원들이 필요한 곳에 어노테이션을 달아서 사용할 수 있게 만들려고 했었다. 하지만 방법이 있기는 했지만 복잡했고 만든다 해도 Interceptor라는 대체가 있었기 때문에 회원 상태검사는 굳이 AOP로 할 필요 없이 Interceptor에서 구현을 했다.

그래서 AOP 어떤식으로 만들고 사용하면 되는지 간단하게 써보고 싶어서 실행속도 측정으로 바꾸게 되었다.

이를 통해서 AOP와 Interceptor의 차이를 이해하게 되었다.






