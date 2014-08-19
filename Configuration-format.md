This page describes the configuration structure that is used by the initializr. The metadata provided through configuration are actually used to generate the [Project metadata json output](Project metadata json format).

This is a full example of configuration

```yml
initializr:
  dependencies:
    - name: Core
      starters:
        - name: Security
          value: security
        - name: AOP
          value: aop
    - name: Data
      starters:
        - name: JDBC
          value: jdbc
        - name: JPA
          value: data-jpa
        - name: MongoDB
          value: data-mongodb
        - name: Redis
          value: redis
        - name: Gemfire
          value: data-gemfire
        - name: Solr
          value: data-solr
  defaults:
    groupId: org.foo
    artifactId: foo-bar
    version: 1.2.4-SNAPSHOT
    name: FooBar
    description: FooBar Project
    packageName: org.foo.demo  
  types:
      - name: Maven POM
        id: pom.xml
        default: false
        action: /pom.xml
      - name: Maven Project
        id: starter.zip
        default: true
        action: /starter.zip
      - name: Gradle Config
        id: build.gradle
        default: false
        action: /build.gradle
      - name: Gradle Project
        id: gradle.zip
        default: false
        action: /starter.zip
  packagings:
    - name: Jar
      id: jar
      default: true
    - name: War
      id: war
      default: false
  javaVersions:
    - id: 1.6
      default: false
    - id: 1.7
      default: true
    - id: 1.8
      default: false
  languages:
    - name: Groovy
      id: groovy
      default: false
    - name: Java
      id: java
      default: true
  bootVersions:
    - name : Latest SNAPSHOT
      id: 1.2.0.BUILD-SNAPSHOT
      default: false
    - name: 1.1.5
      id: 1.1.5.RELEASE
      default: true
    - name: 1.0.2
      id: 1.0.2.RELEASE
      default: false
  defaults:
    groupId: org.acme
    artifactId: sample-project
    packageName: org.acme.demo
  env:
    artifactRepository: https://my-repo/release/
```

### Defaults

The `defaults` element defines the default settings to use to generate a project. For instance, customizing the defaults so that a project is generated with the 'org.acme' groupId and 'foo' artifactId would look like this:

```yml
{
  initializr:
    defaults:
      groupId: org.foo
      artifactId: foo
}
```

These are the elements that you can configure:

* `groupId`
* `artifactId`
* `version`
* `name` (generated from the artifactId if not set)
* `description`
* `packageName` (generated from the name if not set)

## Env

The `env` element defines environment option that the service uses.

These are the elements that you can configure:

* `artifactRepository`: the URL of the (maven) repository that should be used to download dependencies. At this point it is only used to download the Spring Boot CLI distribution bundle