# webflux-kotlin-nuxt-app [![Build Status](https://travis-ci.org/daggerok/webflux-kotlin-nuxt-app.svg?branch=master)](https://travis-ci.org/daggerok/webflux-kotlin-nuxt-app)
## Build and run

Old project, built on its own era versions (no upgrades): JDK 8 (Gradle 6.0.1 wrapper works with JDK 8 to 13), Spring Boot 2.2, Kotlin 1.3. The Nuxt 2.11 UI is built by Gradle with the Node 13.3.0 and npm 6.13.4 it downloads itself (no local Node needed, but `fibers` is compiled by node-gyp, which needs Python 3.8 or older and a C++ compiler; Node 13 has no Apple Silicon build, so build on Linux, Intel Mac or in CI).

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)   # macOS; on Linux point it to any JDK 8
./gradlew build                                     # builds ui (nuxt generate) and the server jar
java -jar build/libs/*.jar                          # run on http://127.0.0.1:8080
```

`ui/package-lock.json` pins the UI dependencies as they were on 2019-12-22 (last UI commit): without it a fresh `npm install` pulls newer transitive packages that break Nuxt 2.11. It was made with:

```bash
cd ui && npx npm@6.13.4 install --before=2019-12-22T03:10:19+02:00 --package-lock-only
```

Server only, without the UI (works on any machine): `./gradlew build -x :ui:build`

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml), `./gradlew build` on JDK 8.


Spring WebFlux reactive non-blocking streamming backend + Nuxt.js Vuetify mobile first Frontend

## branches

* [material-design-icons-iconfont npm package](https://jossef.github.io/material-design-icons-iconfont/)
* [using ionic](https://github.com/daggerok/webflux-kotlin-nuxt-app/tree/ionic)
* [using vuetify](https://github.com/daggerok/webflux-kotlin-nuxt-app/tree/master)

## run

```bash
./gradlew bootRun
```

open http://127.0.0.1:8080/ in iPhone or Android

## test jar

```bash
java -jar build/libs/*.jar
http :8080/
http :8080/not-found
http :8080/api/message 
http --stream :8080/api/messages 
```

## resources

* https://github.com/bmuschko/gradle-docker-plugin/blob/master/src/docs/samples/code/spring-boot-plugin/basic/kotlin/build.gradle.kts
* https://github.com/daggerok/ng2-redux-pooling/blob/570c996035129d5cbec41487ad9ac463d0fd3cf6/docker/build.gradle
* https://unix.stackexchange.com/questions/84814/health-check-of-web-page-using-curl
* https://github.com/maoberlehner/vuex-map-fields
* https://chunkbytes.com/2019/02/v-model-with-vuex/
* https://github.com/vuejs/vuex/issues/1037
* [Nuxt.js Vuetify module](https://github.com/nuxt-community/vuetify-module)
* [Vuetify icons setup](https://vuetifyjs.com/ru/customization/icons)
* [Nuxt.js web font loader](https://github.com/Developmint/nuxt-webfontloader)
* [Issue: Malformed markup: Attribute "..." appears more than once in element](https://github.com/thymeleaf/thymeleaf/issues/572)
* [webpack split-chunks plugin](https://webpack.js.org/plugins/split-chunks-plugin/)
* [Nuxt.js split chunks max size configuration.](https://github.com/nuxt/nuxt.js/issues/2201)
* https://github.com/daggerok/typescript-ionic-nuxt-app
* https://github.com/daggerok/spring-boot-nuxt-spa
* https://github.com/daggerok/vue-ionic-example
* https://github.com/daggerok/ionic-nuxt-app
* https://github.com/daggerok/nuxt-examples
* https://github.com/daggerok/vue-examples
* [WebFlux CORS](https://stackoverflow.com/a/49571895/1490636)
* [Vue for index](https://stackoverflow.com/a/52658488/1490636)
* https://ionicons.com/usage
* [Nuxt.js ionicons](https://www.youtube.com/watch?v=1TxCcWgoZbQ)
* https://github.com/daggerok/gitignore-idea-runConfigurations
* https://stackoverflow.com/questions/47631243/spring-5-reactive-webexceptionhandler-is-not-getting-called
* https://docs.spring.io/spring-boot/docs/2.0.0.M7/reference/html/boot-features-developing-web-applications.html#boot-features-webflux-error-handling
* https://jar-download.com/artifacts/org.thymeleaf/thymeleaf-spring5/3.0.10.RELEASE/source-code/org/thymeleaf/spring5/view/reactive/ThymeleafReactiveViewResolver.java
* https://github.com/reactor/reactor-kotlin-extensions
* [Official Gradle documentation](https://docs.gradle.org)
* [Spring Boot Gradle Plugin Reference Guide](https://docs.spring.io/spring-boot/docs/2.2.2.RELEASE/gradle-plugin/reference/html/)
* [Coroutines section of the Spring Framework Documentation](https://docs.spring.io/spring/docs/5.2.2.RELEASE/spring-framework-reference/languages.html#coroutines)
* [Thymeleaf](https://docs.spring.io/spring-boot/docs/2.2.2.RELEASE/reference/htmlsingle/#boot-features-spring-mvc-template-engines)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/docs/2.2.2.RELEASE/reference/htmlsingle/#using-boot-devtools)
* [Handling Form Submission](https://spring.io/guides/gs/handling-form-submission/)
* [Gradle Build Scans – insights for your project's build](https://scans.gradle.com#gradle)
