This page describes the json structure that is used by the initializr. Such structure can be used by third party clients to provide a list of options and default settings that can be used to request the creation of a project.

This is a full example of a json output for a particular service:

```json
{
   "dependencies": [
      {
         "name": "Core",
         "content": [
            {
               "name": "Security",
               "id": "security",
               "description": "Support for Spring Security"
            },
            {
               "name": "AOP",
               "id": "aop"
            }
         ]
      },
      {
         "name": "I/O",
         "content": [
            {
               "name": "Batch",
               "id": "batch"
            },
            {
               "name": "Integration",
               "id": "integration"
            },
            {
               "name": "AMQP",
               "id": "amqp"
            }
         ]
      },
      {
         "name": "Custom",
         "content": [
            {
               "name": "Foo",
               "id": "org.acme:foo"
            }
         ]
      },
   ],
   "types": [
      {
         "name": "Maven POM",
         "id": "pom.xml",
         "action": "/pom.xml",
         "tags": {
            "build": "maven",
            "format": "build"
         },
         "default": false
      },
      {
         "name": "Maven Project",
         "id": "starter.zip",
         "action": "/starter.zip",
         "tags": {
            "build": "maven",
            "format": "project"
         },
         "default": true
      }
   ],
   "packagings": [
      {
         "name": "Jar",
         "id": "jar",
         "default": true
      },
      {
         "name": "war",
         "id": "war",
         "default": false
      },
   ],
   "javaVersions": [
      {
         "name": "1.7",
         "id": "1.7",
         "default": true
      },
      {
         "name": "1.8",
         "id": "1.8",
         "default": false
      }
   ],
   "languages": [
      {
         "name": "Groovy",
         "id": "groovy",
         "default": false
      }
      {
         "name": "Java",
         "id": "java",
         "default": true
      },
   ],
   "bootVersions":[
      {
         "name": "Latest",
         "id": "1.1.3.RELEASE",
         "default": false
      },
      {
         "name": "1.1.2",
         "id": "1.1.2.RELEASE",
         "default": false
      },
      {
         "name": "1.0.2",
         "id": "1.0.2.RELEASE",
         "default": false
      },
   ],
   "defaults": {
      "groupId": "org.test",
      "artifactId": "demo",
      "version": "0.0.1-SNAPSHOT",
      "name": "demo",
      "description": "Demo project for Spring Boot",
      "packageName": "demo"
   }
}
```

## Content

Any third party client can retrieve the capabilities of the service by issuing a `GET` on the root URL. The current capabilities are the following:

* Project dependencies: these are the _starters_ really or actually any dependency that we might want to add to the project.
* Project types: these define the action that can be invoked on this service and a description of what it would produce (for instance a zip holding a pre-configured Maven project). Each type may have one more tags that further define what it generates
* Packaging: the kind of projects to generate. This merely gives a hint to the component responsible to generate the project (for instance, generate an executable _jar_ project)
* Java version: the supported java versions
* Language: the language to use (e.g. Java)
* Boot version: the Spring Boot version to use
* Default settings: the settings to use to create a project

All these capabilities are described below

### Project dependencies

A dependency is usually the coordinates of a _starter_ module but it can be just as well be a regular dependency. A typical dependency structure looks like this:

```json
{
  "name": "Display name",
  "id": "org.acme.project:project-starter-foo"
  "description": "What starter foo does"
}
```

The name is used as a display name to be shown in whatever UI used by the remote client. The id can be anything, really as the actual dependency definition is defined through configuration. If no id is defined, a default one is built using the `groupId` and `artifactId` of the dependency. Note in particular that the version is **never** used as part of an automatic id.

Each dependency belongs to a group. The idea of the group is to gather similar dependencies and order them. Here is a `core` group that illustrates this feature:

```json
{
  "name": "Core",
  "content": [
    {
      "name": "Security",
      "id": "security"
    },
    {
      "name": "Web",
      "id": "web"
    }
  ]
}
```

### Project types

The `types` element defines what kind of project can be generated and how. For instance, if the service exposes the capability to generate a Maven project, this would look like this:

```json
{
  "id": "starter.zip",
  "name": "Maven Project",
  "action": "/starter.zip",
  "tags": {
    "build": "maven",
    "format": "project"
  },
  "default": true
}
```

The default attribute is a hint to select what the service consider to be a good default. It is used in a similar way for other components (java versions, languages, etc).

The `action` attribute defines the endpoint the client should contact to actually generate a project of that type. Extensions can therefore create custom endpoints and defined them through configuration.

The `tags` object is used to categorize the project type and give _hints_ to 3rd party client. For instance, the _build_ tag defines the build system the project is going to use and the _format_ tag defines the format of the generated content (i.e. here a complete project vs. a build file. Note that the `Content-type` header of the reply provides additional metadata).

### Packaging

The `packagings` element defines the kind of project that should be generated. 

```json
{
  "name": "jar",
  "id": "java",
  "default": true
}
```

The obvious values for this element are `jar` and `war`.

### Java version

The `javaVersions` element provides a list of possible java versions for the project:

```json
{
  "id": "1.7",
  "name": "1.7",
  "default": true
}
```

### Languages

The `languages` element provides a list of possible languages for the project:

```json
{
  "id": "java",
  "name": "Java",
  "default": true
}
```

### Boot version

The `bootVersions` element provides the list of available boot versions

```json
{
  "id": "1.1.3.RELEASE",
  "name": "1.1.3",
  "default": true
}
```

## Defaults

The `defaults` element defines the default settings that should be used to generate a project. It can also be used to initialize the form that the user should fill to request the creation of a project. The defaults that are specified in the various section is used to fill in some of these items.

```json
{
  "groupId": "org.test",
  "artifactId": "demo",
  "version": "0.0.1-SNAPSHOT",
  "name": "demo",
  "description": "Demo project for Spring Boot",
  "packageName": "demo",
  "type": "starter.zip",
  "packaging": "jar",
  "javaVersion": "1.7",
  "language": "java",
  "bootVersion": "1.1.5.RELEASE"
}
```