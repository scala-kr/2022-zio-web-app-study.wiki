
## 멀티 프로젝트 만드는 법
- 단일 프로젝트로 만들고, 프로젝트 루트의 `build.sbt` 파일에서 Project 오브젝트르 정의하면 프로젝트이름에 해당하는 디렉토리가 생성됩니다.
- 프로젝트 디렉토리 이름을 지정할 수도 있고, 지정하지 않았다면 Project 오브젝트의 변수 이름이 디렉토리 이름이 됩니다.
- 서브 프로젝트 사이의 의존성도 설정할 수 있습니다.
- 방금 설명한 대로 작성한 [multi project example](https://github.com/serious8builder/skeleton-scala-multi-project-a) 입니다 


```scala
ThisBuild / version := "0.1.0-SNAPSHOT"

ThisBuild / scalaVersion := "2.13.8"

lazy val commonLibs = Seq(
  "dev.zio" %% "zio" % zioVersion,
  "dev.zio" %% "zio-test" % zioVersion % Test,
  "dev.zio" %% "zio-test-sbt" % zioVersion % Test,
  "io.d11" %% "zhttp" % "2.0.0-RC10",
)

lazy val otherLibs = Seq(
  "dev.zio" %% "zio-config" % zioConfigVersion,
  "dev.zio" %% "zio-config-magnolia" % zioConfigVersion,
)


lazy val root = (project in file("."))
  .settings(
    name := "starter-project-demo",
  )


lazy val util = project
  .settings(
    name := "util",
    libraryDependencies ++= commonLibs,
  )

lazy val core = project   // Same as (project in file("core"))
  .settings(
    name := "core",
    libraryDependencies ++= commonLibs ++ otherLibs,
  )
  .dependsOn(util)
```

## References
- [sbt document](https://www.scala-sbt.org/1.x/docs/Multi-Project.html)