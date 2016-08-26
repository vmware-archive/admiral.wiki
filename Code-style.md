# Basics

## License

Each source file must specify the license at the very top of the file:

```
/*
 * Copyright (c) 2016 VMware, Inc. All Rights Reserved.
 *
 * This product is licensed to you under the Apache License, Version 2.0 (the "License").
 * You may not use this product except in compliance with the License.
 *
 * This product may include a number of subcomponents with separate copyright notices
 * and license terms. Your use of these subcomponents is subject to the terms and
 * conditions of the subcomponent's license, as noted in the LICENSE file.
 */
```
License header file [contrib/header.txt](../contrib/header.txt)

## Line length

Length is set to 100 characters.

## Import statements

The order of import statements is:

- import static `java.*`
- import static `javax.*`
- _blank line_
- import static all other imports
- _blank line_
- import static `com.vmware.*`
- _blank line_
- import `java.*`
- import `javax.*`
- _blank line_
- import all other imports
- _blank line_
- import `com.vmware.*`

## Comments

Comments are always placed at independent line.
Do not append the comment at the end of the line.

**Wrong**
```java
host.setLoggingLevel(Level.OFF);  // setting log level OFF
```

**Correct**
```java
// setting log level OFF
host.setLoggingLevel(Level.OFF);
```

## Commit message

Follow the widely used format:

- [Commit Guidelines section of Pro Git](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Commit-Guidelines)
- ["Shiny new commit styles" from Github blog](https://github.com/blog/926-shiny-new-commit-styles)

## Checkstyle

Checkstyle runs as part of maven validate lifecycle.

You can call it manually like `mvn validate` or `mvn checkstyle:checkstyle`.

Checkstyle file: [checkstyle.xml](../tools/build/checkstyle.xml)