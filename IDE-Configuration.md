## Intellij
- Could not target platform: 'Java SE 13' using tool chain: 'JDK 11 (11)'
  1. Navigate to: File -> Settings -> Build, Execution, Deployment -> Build Tools -> Gradle
  2. Gradle JVM: change to version 1.13
- SpringBoot devtools livereload is not working
  1. You need to enable the "Make project automatically" option. You can find it in Settings – Build, Execution, Deployment – Compiler
  2. To open the registry, just press <kbd>Ctrl</kbd>-<kbd>Alt</kbd>-<kbd>Shift</kbd>-<kbd>/</kbd>. In the registry window, enable the "compiler.automake.allow.when.app.running" check-box.
