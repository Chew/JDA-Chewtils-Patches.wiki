Migrating from JDA-Utilities is super easy, barely an inconvenience. If you're already using JDA-Utilities, you just need to change the Group and Artifact IDs.

```xml
  <dependency>
    <groupId>pw.chew</groupId>
    <artifactId>jda-chewtils</artifactId>
    <version>version</version>
    <scope>compile</scope>
    <type>pom</type>
  </dependency>
```

The "version" is ![Bintray](https://img.shields.io/bintray/v/chew/projects/JDA-Chewtils?label=latest) minus the "v".

As of now, no methods have been removed or modified in any breaking way, simply more features have been added. See [Features](Features) for a list of changes.