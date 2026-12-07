![jfxcentral2 banner](banner.png)

# JFXCentral 2

JFXCentral 2 is a JavaFX application for exploring the JavaFX ecosystem. This
repository contains the application and its reusable components for desktop,
browser, and mobile targets.

![JFXCentral 2 screenshot](jfxcentral.jpg)

## Project status

The current Maven project version is `1.0-SNAPSHOT`. The build is configured
for JDK 25 and includes desktop, browser, Android, and iOS targets.

## Project modules

| Module | Purpose |
| --- | --- |
| `app` | Main application, pages, and desktop/browser/mobile entry points |
| `components` | Reusable JavaFX UI components |
| `sampler` | Component showcase |
| `mobile` | Mobile-specific application code |
| `iconfont` | Icon font resources |

## Requirements

- JDK 25

The project includes the Maven Wrapper, so a separate Maven installation is
not required.

## Build and test

Build the project and run the checks used by CI:

```bash
./mvnw -B verify
```

Run the component module's tests:

```bash
./mvnw -pl components test
```

## Run the application

Run the desktop application from the IDE by launching `JFXCentral2App`, or use
the JavaFX Maven plugin:

```bash
./mvnw -pl app javafx:run
```

To run the browser version locally, install the project modules first and then
start the JPro application:

```bash
./mvnw install
./mvnw -pl app jpro:run
```

## Mobile builds

Mobile builds use GluonFX and require the appropriate Gluon GraalVM and
platform-specific SDKs. For example, build an Android package with:

```bash
./mvnw -pl app -Pandroid gluonfx:build gluonfx:package
```

For iOS, use the `ios` profile and configure the required Apple development
tools and signing credentials:

```bash
./mvnw -pl app -Pios gluonfx:build gluonfx:package
```

## Reporting issues

- Report application or technical issues in the
  [JFXCentral 2 issue tracker](https://github.com/dlsc-software-consulting-gmbh/jfxcentral2/issues).
- Report data or content issues in the
  [jfxcentral-data issue tracker](https://github.com/dlsc-software-consulting-gmbh/jfxcentral-data/issues).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request
guidelines. Please read the [Code of Conduct](CODE_OF_CONDUCT.md) before
participating.

## Security

Please report security vulnerabilities privately. See [SECURITY.md](SECURITY.md)
for reporting instructions.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for notable project changes.

## License

JFXCentral 2 is licensed under the [Apache License, Version 2.0](LICENSE).
