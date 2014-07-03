This page describes the json structure that is used by the initializr. At this point, this is more of a candidate format really until we properly implement it.

This is a full example of a json output for a particular service:

```json
{
   "dependencies":[
      {
         "name":"Core",
         "content":[
            {
               "id": "org.springframework.boot:spring-boot-starter-security",
               "name": "Security"
            },
            {
               "id": "org.springframework.boot:spring-boot-starter-aop",
               "name": "AOP",
               "description": "Support for aspect-oriented programming including spring-aop and AspectJ."
            }
         ]
      },
      {
         "name":"I/O",
         "content":[
            {
               "id": "org.springframework.boot:spring-boot-starter-batch",
               "name": "Batch"
            },
            {
               "id": "org.springframework.boot:spring-boot-starter-integration",
               "name": "Integration"
            },
            {
               "id": "org.springframework.boot:spring-boot-starter-amqp",
               "name": "AMQP"
            }
         ]
      },
      {
         "name":"Custom",
         "content":[
            {
               "id": "org.acme:foo:1.2.5.RELEASE",
               "name": "Foo",
               "description": "Some interesting description of foo"
            }
         ]
      },
   ],
   "types":[
      {
         "id": "pom.xml",
         "name": "Maven POM",
         "description": "Generate a single pom for the project.",
         "action": "/pom.xml",
         "default": false
      },
      {
         "id": "starter.zip",
         "name": "Maven Project",
         "description": "Generate a Maven project.",
         "action": "/starter.zip",
         "default": true
      }
   ],
   "packagings":[
      {
         "id": "jar",
         "name": "Jar",
         "selected": true
      },
      {
         "id": "war",
         "name": "war",
         "description": "Create a web application project.",
         "selected": false
      },
   ],
   "javaVersions":[
      {
         "id": "1.7",
         "name": "1.7",
         "default": true
      },
      {
         "id": "1.8",
         "name": "1.8",
         "default": false
      }
   ],
   "languages":[
      {
         "id": "groovy",
         "name": "Groovy",
         "description": "Create a Groovy-based project.",
         "selected": false
      }
      {
         "id": "java",
         "name": "Java",
         "selected": true
      },
   ],
   "bootVersions":[
      {
         "id": "1.1.3.RELEASE",
         "name": "1.1.3",
         "selected": false
      },
      {
         "id": "1.1.2.RELEASE",
         "name": "1.1.2",
         "selected": false
      },
      {
         "id": "1.0.2.RELEASE",
         "name": "1.0.2",
         "description": "Latest maintenance release of 1.0.x",
         "selected": false
      },
   ]
}
```

## Content

Any third party client can retrieve the capabilities of the service by issuing a `GET` on the root URL. The current capabilities are the following:

* Project dependencies: these are the _starters_ really or actually any dependency that we might want to add to the project.
* Project types: these define the action that can be invoked on this service and a description of what it would produce (for instance a zip holding a pre-configured Maven project)
* Packaging: the kind of projects to generate. This merely gives a hint to the component responsible to generate the project (for instance, generate an executable _jar_ project)
* Java version: the supported java versions
* Language: the language to use (e.g. Java)
* Boot version: the Spring Boot version to use

All these capabilities are described below

### Project dependencies

A dependency is usually the coordinates of a _starter_ module but it can be just as well be a regular dependency. A typical dependency structure looks like this:

```json
{
  "name": "Display name",
  "description": "My foo starter",
  "id": "org.acme.project:project-starter-foo:1.0.1"
}
```

The name is used as a display name to be shown in whatever UI used by the remote client. The description is optional and is used to provide additional information about the dependency. Similar attributes are used by other concepts.

Note that a single dependency entry may actually add several dependencies to the project. The service configuration may in the future define extra dependencies for a given entry.

If no version is provided, it is assumed to be driven by the chosen boot version (i.e. `org.foo:bar` vs. `org.foo:bar:1.2.4.RELEASE`).

Each dependency belong to a group. The idea of the group is to gather similar dependencies and order them. Here is a `core` group that illustrate this feature:

```json
{
  "name": "Core",
  "description": "A description for the core features provided by this group",
  "content": [
    {
      "name": "Security",
      "id": "org.springframework.boot:spring-boot-starter-security"
    },
    {
      "name": "Web",
      "description": "Provides the necessary to build a REST service with JSON",
      "id": "org.springframework.boot:spring-boot-starter-web"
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
  "description": "Creates a Maven project in zip format",
  "action": "/starter.zip",
  "default": true
}
```

The default attribute is a hint to select what the service consider to be a good default. It is used in a similar way for other components (java versions, languages, etc).

### Packaging

The `packagings` element is a hint to the kind of project should be generated

```json
{
  "id": "java",
  "name": "war",
  "default": false
}
```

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

