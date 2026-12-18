# Java Programming

**CIS 084 · San José City College** · 7 labs and projects

Each project has its own lowercase, hyphenated folder. The index follows the course schedule, so skipped numbers are weeks without a separate repository. These are the coursework snapshots prepared for this portfolio.

## Course index

| Week | Exercise |
| :---: | --- |
| 04 | [Primitive data types](week-04-lab/) |
| 05–06 | [References and data structures](week-05-06-birthday-lookup/) |
| 07 | [Boolean variables](week-07-lab/) |
| 08 | [Control structures](week-08-lab/) |
| 09 | [Functions and procedures](week-09-lab/) |
| 10–13 | [Objects, methods, classes, and inheritance](week-10-13-project-spotify-like-app/) |

## Run a project

Enter the folder with that exercise’s `pom.xml` before building or running it. Each Maven project is independent and retains its original compiler settings. Use **JDK 17** with Maven, then run `mvn test`. The original projects target Java 7; JDK 20 and newer no longer support that compiler target. If you have multiple JDKs installed, use `mvn -v` to confirm Maven is using JDK 17. Run exercises that read local JSON from the same project folder.

The audio projects contain the catalog JSON, but the original repositories did not include the referenced WAV files. Playback needs those files in the project's `src/main/java/com/cis084javaprogramming/wav/` directory.

Generated build output and machine-specific editor settings were left in the originals rather than imported.

The birthday lookup includes fictional sample records.
