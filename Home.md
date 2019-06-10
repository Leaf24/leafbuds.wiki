IntelliJ Settings
-----------------

* 공통 적용할 설정의 범위* 
  * Code Style (schemes)
  * EqualsHashCodeTemplates
  * Refactoring
  * ToStringTemplates

* 공통 설정 파일
  * LINK : [settings-common-171020.jar](https://github.com/Leaf24/leafbuds/raw/master/files/intellij/settings-common-171020.jar)
  * 사용법: [https://www.jetbrains.com/help/idea/exporting-and-importing-settings.html](https://www.jetbrains.com/help/idea/exporting-and-importing-settings.html)

256bit 사용을 위한 jdk 설정.
---------------------------

```shell
vi $JAVA_HOME/jre/lib/security/java.security
crypto.policy=unlimited
```
