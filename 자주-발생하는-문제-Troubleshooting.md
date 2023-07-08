## IntelliJ에서 sbt에 추가한 의존성을 사용할 수 없음
![sbt settings](https://github.com/scala-kr/2022-zio-web-app-study/assets/48788892/3f44c4d3-d749-475e-9e84-16237b0abc90)

Preferences - build - sbt에서 sbt source, project reload, builds 설정을 활성화하면  
IntelliJ가 SBT를 이용해 프로젝트 의존성을 관리합니다.

참고: https://www.baeldung.com/scala/intellij-with-sbt


<br>
<br>
<br>
<br>
<br>


## sbt: `error: overloaded method value % with alternatives`

### 증상

```scala
// build.sbt 중
libraryDependencies ++= Seq(
      "dev.zio" %% "zio" % zioVersion,
      "dev.zio" %% "zio-test" % zioVersion % test,
)
```

이렇게 설정하고 sbt를 띄우면 이런 오류가 납니다. 

```
error: overloaded method value % with alternatives:
(configurations: String)sbt.librarymanagement.ModuleID <and>
(configuration: sbt.librarymanagement.ConfigRef)sbt.librarymanagement.ModuleID <and>
(configuration: sbt.librarymanagement.Configuration)sbt.librarymanagement.ModuleID
cannot be applied to (sbt.TaskKey[Unit])
"dev.zio" %% "zio-test" % zioVersion % test,
^
sbt.compiler.EvalException: Type error in expression
```

### 해결방법

`% test`를 `% "test"`나 `% Test`로 바꿉니다.

### 원인

스칼라에서는 Int, Boolean 같은 모든 원시 타입들조차 클래스고 + - 같은 연산자들도 이 클래스의 메소드라 어떤 의미에서는 자바보다 더 OOP에 진심인 언어라고도 할 수 있어요.

sbt의 DSL도 이런 식으로 되어 있어서 "dev.zio" %% "zio-test" % zioVersion % "test" 를 implicit conversion까지 포함해서 메소드 체인 형태로 풀어보면 아래와 같습니다.  (참고: https://docs.scala-lang.org/tour/operators.html)

```scala
stringToOrganization("dev.zio"): Organization
  .%%("zio-test")              : OrganizationArtifactName
  .%(zioVersion)               : ModuleID
  .%("test")                   : ModuleID
```
 
ModuleID의 % 메소드는 String, ConfigRef 또는 Organization 파라미터를 받을 수 있도록 오버로드 되어있는데 셋 다 아닌 test: TaskKey[Unit]에 대한 정의가 없으니 오류가 난거죠.