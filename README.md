# CampusBoot

A tiny Spring-Boot-style framework built with **Java Reflection** and **custom annotations** (Java 11+, no external libraries).

- **Student:** Swapnil Nag Swachha
- **ID:** IT24001

## Annotations

| Annotation | Target | Elements | Purpose |
|---|---|---|---|
| `@Component` | Class | `String value() default ""` | Marks a class to be created and managed by the container |
| `@Value` | Field | `String value()` | Injects a config value into the field |
| `@Range` | Field | `int min()`, `int max()`, `String message() default "Value out of range"` | Validates an `int` field |
| `@Route` | Method | `String path()` (`value()` also accepted) | Maps a URL path to a method |

All have `@Retention(RetentionPolicy.RUNTIME)`.
`@Route` also has `value()` so the starter shorthand `@Route("/hello")` compiles.

## Classes

| File | Role |
|---|---|
| `Container` | `scan()` creates `@Component` beans (name = `value()` or lower-camel class name); `injectValues()` sets `@Value` fields (String/int); `getBean()` |
| `Validator` | `validate(Object)` returns `field - message (actual: value)` for each `@Range` violation |
| `Router` | `dispatch(Container, path)` invokes the matching `@Route` method, else `404 Not Found: <path>` |
| `GradeController`, `ReportPrinter`, `Student`, `Main` | Starter code |

## Run

```bash
javac *.java
java Main
```

## Expected Output

```
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

## Reflection Answers

See [`answers.txt`](answers.txt).
