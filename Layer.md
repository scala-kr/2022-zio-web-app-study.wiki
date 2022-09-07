## goal: 온도와 풍속을 알려주는 program


```scala
import zio._  

// 온도계
class Thermometer {  
  def now(region: String): UIO[String] =  
    ZIO.succeed(findNow(region)) // region을 활용해 온도를 구함  (외부 API 연동)
}  

// 풍속계
class WindVane {  
  def now(region: String): UIO[String] =  
    ZIO.succeed(findNow(region)) // region을 활용해 풍속을 구함  (외부 API 연동)
}  

// 기상청
class MeteorologicalAdministration {  
  private val thermometer: Thermometer = new Thermometer()  
  private val windVane: WindVane = new WindVane()  
  
  def nowWeather(): UIO[String] = for {  
    t <- thermometer.now("서울")  
    w <- windVane.now("서울")  
    res = s"온도: $t 바람:$w"  
  } yield res  
}
```

why dependency injection
- `기상청`은 `온도계`와 `풍속계` 의존성이 있음
- 하지만 의존성 제어 불가
- 예를 들어 외부 API 연동 없이 `기상청`의 `nowWeather` 함수 테스트 불가


## Step 1: 의존성 역전


```scala
class MeteorologicalAdministration(thermometer: Thermometer, windVane: WindVane) {  
  def nowWeather(): UIO[String] = for {  
    t <- thermometer.now("서울")  
    w <- windVane.now("서울")  
    res = s"온도: $t 바람:$w"  
  } yield res  
}  
  
val thermometer = new Thermometer()  
val windVane = new WindVane()  
val ma = new MeteorologicalAdministration(thermometer, windVane)  
  
ma.nowWeather()
```
- 이제 `기상청`은 `온도계`, `풍속계`와  디커플링 되었다.
-  `온도계`, `풍속계`를 인스턴스로 만들어 `기상청`에 전달할 수 있게 되었다


## Step 2: 구현에서 분리
- 디커플 되긴 했지만, 여전히 `기상청`은 구체 클래스와 연결된다
- interface를 이용해 implementation과 분리시키자

```scala
trait Thermometer {  
  def now(region: String): UIO[String]  
}  
  
trait WindVane {  
  def now(region: String): UIO[String]  
}  
  
class KoreaThermometer extends Thermometer {  
  def now(region: String): UIO[String] =  
    ZIO.succeed(findNow(region)) // region을 활용해 온도를 구함  (외부 API 연동)
}  
  
class KoreaWindVane extends WindVane {  
  def now(region: String): UIO[String] =  
    ZIO.succeed(findNow(region)) // region을 활용해 풍속을 구함  (외부 API 연동)
}  
  
trait MeteorologicalAdministration {  
  def nowWeather(): UIO[String]  
}  
  
class MeteorologicalAdministrationLive(  
    thermometer: Thermometer,  
    windVane: WindVane  
) {  
  def nowWeather(): UIO[String] = for {  
    t <- thermometer.now("서울")  
    w <- windVane.now("서울")  
    res = s"온도: $t 바람:$w"  
  } yield res  
}  
  
val thermometer = new KoreaThermometer()  
val windVane = new KoreaWindVane()  
val ma = new MeteorologicalAdministrationLive(thermometer, windVane)  
  
ma.nowWeather()
```

- 이제 fake 주현을 사용해 외부 연결 없이 `기상청`을 test할 수 있다

```scala
class FakeThermometer extends Thermometer {  
  def now(region: String): UIO[String] =  
    ZIO.succeed("30 도")   
}  
  
class FakeWindVane extends WindVane {  
  def now(region: String): UIO[String] =  
    ZIO.succeed("1 m/s")   
}  
  
val thermometer = new FakeThermometer()  
val windVane = new FakeWindVane()  
val ma = new MeteorologicalAdministrationLive(thermometer, windVane)  
  
ma.nowWeather
```


## Step 3: Binding Interfaces to their Implementations 

- 이전 단계에서 성공적으로 분리시킴
- 하지만 종속성이 증가할 수 있음
- 필요할 때마다 종속성을 수동으로 주입하는건 힘듬
- zio는 필요할 때마다 컨테이너에서 필요한 종속성을 요청 가능

```scala
val thermometer = new KoreaThermometer()  
val windVane = new KoreaWindVane()  
val ma = new MeteorologicalAdministrationLive(thermometer, windVane)  
  
val environment = ZEnvironment[  
  KoreaThermometer,  
  KoreaWindVane,  
  MeteorologicalAdministrationLive  
](thermometer, windVane, ma)
```

- 이제 `기상청`, `온도계`, `풍속계`가 필요할 때마다 environment에 요청 가능


```scala
val workflow: ZIO[Any, Nothing, Unit] =  
  for {  
    t <- environment.get[Thermometer].now("서울")  
    w <- environment.get[WindVane].now("서울")  
  } yield ()
```
