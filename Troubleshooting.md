This page contains a list of common issues (and solutions) users may face in certain environments, and which are too specific to necessitate master branch code updates.

1. Java application may throw a `NoSuchMethodError` exception when attempting to submit a transaction to a contract through a gateway.
   - Applications impacted: `importer`, `regulator`, `exportingentity`.
   - This could be because of a `netty` package dependency conflict. Both Spring and GRPC (`io.grpc`) depend on `netty` and may end up importing different versions, causing a runtime error.
   - Solution: Upgrade Spring to the latest `RELEASE` version listed in the [Maven Repositories](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-gradle-plugin) by editing Line 2 in the project's `build.gradle` file; e.g., [this line](https://github.com/HyperledgerHandsOn/trade-apps/blob/master/importer/build.gradle#L2) in the `importer` app.
