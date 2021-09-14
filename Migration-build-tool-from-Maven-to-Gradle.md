
### Start Gradle

> Maven 에서 Gradle 로 빌드툴을 변경하려고 한다.  
> Maven 의 경우, pom.xml 파일을 통해 빌드를 설정한다.  
> Gradle 은 이 설정파일을 기준으로 [`automatic conversion`](https://docs.gradle.org/7.0.1/userguide/migrating_from_maven.html) 기능을 제공한다.

### [Initialize gradle by pom.xml](https://docs.gradle.org/current/userguide/build_init_plugin.html#sec:pom_maven_conversion)

```
gradle init --type pom --dsl groovy
```

> 해당 기능은 pom.xml 의 `<dependencies>` 및 `<modules>` 태그를 순환하며 문자열을 변환시킨다.  
> 이는 `multi-module` 방식의 프로젝트에서도 변환이 가능하게 도와준다.  
> 하지만, 반대로 적용안되는 사례도 존재했다.  

### Exception Case

1. 나는 `<dependencyManagement>`를 통해 모듈을 정리한 pom.xml 을 `import` 받아서 의존성을 관리했는데, 해당방식은 적용되지 않았다.)
2. root 가 아닌 `<packaging>pom</packaging>` 형식의 pom.xml 도 적용대상에서 제외된다. -> [이유]

> 위 두가지 방식에 대해 적용안되는 이유를 조사해보았다.  
> 우선 `git init --type pom` 은 [jbaruch/maven2gradle](https://github.com/jbaruch/maven2gradle) 을 기반으로 제작되었다.  
> 그렇기에 해당 소스를 확인하면, 어느정도 그 이유를 알수 있었다.
> - [1번 이유](https://github.com/jbaruch/maven2gradle/blob/master/src/main/groovy/org/gradle/tools/Maven2Gradle.groovy#L295)  
>   - dependency 는 project.dependencies.dependency 만을 취급한다.
> - [2번 이유](https://github.com/jbaruch/maven2gradle/blob/master/src/main/groovy/org/gradle/tools/Maven2Gradle.groovy#L227)
>   - pom packaging 형식은 module 에서 제외된다.

### Practice

#### 1. 변환조건 맞춤
- root 가 아닌 `pom` 패키지형태의 파일에서 `dependencies` 를 각 Application 에 직접 기재한다.

#### 2. Gradle init
```
gradle init --type pom --dsl groovy
```

#### 3. buildSrc
- `buildSrc\src\main\groovy` 에서 `root` 설정이 옮겨진 `.gradle` 파일이 존재한다.
- 해당 위치에 필요에따라 `dependencies` 묶음 파일을 plugin 묶음으로 보관한다.
- Gradle 실행시 buildSrc 존재를 확인하여 자동빌드된다.
- 빌드된 plugin은 각 Application 설정에서 사용할 수 있다.

### Conclusion

> Maven 프로젝트를 Gradle 로 변경할 때, 그 의존성은 `최상위 부모 pom` 이 아닌 이상에는 각각 모듈에 포함시켜서 정리한 후 진행해야 건강에 좋다.
