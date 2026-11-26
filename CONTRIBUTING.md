# Contributing to Thymeleaf

Thymeleaf is released under the Apache License 2.0. If you would like to contribute something, or want to hack on the
code, this document should help you get started. It applies to every Thymeleaf repository.


## Code of Conduct

Thymeleaf follows the [Thymeleaf Code of Conduct][code-of-conduct]. By participating, you are expected to uphold it.
Please report unacceptable behavior to [admin@thymeleaf.org](mailto:admin@thymeleaf.org).


## Using GitHub Issues

We use GitHub issues to track bugs and enhancements. If you have a general usage question, please ask on
[Stack Overflow][stackoverflow]: the Thymeleaf maintainers and the broader community monitor the
[`thymeleaf`][stackoverflow-thymeleaf] tag.

If you are reporting a bug, please help to speed up problem diagnosis by providing as much information as possible:

- the versions of Thymeleaf and of any involved extensions;
- your environment: the versions of Spring, Spring Boot, Java or any other relevant libraries;
- detailed steps to reproduce the problem, and any workarounds you may have found.

Ideally, that would include a small sample application that reproduces the problem, written in Java and as
self-contained as possible (for example, a Spring Boot application).

Please do **not** report security vulnerabilities as issues: follow the repository's security policy instead (its own
`SECURITY.md`, or else the [Thymeleaf one](https://github.com/thymeleaf/.github/blob/main/SECURITY.md)).


## Before Submitting a Contribution

Before submitting a contribution that is not an obvious or trivial fix, open an issue to talk about your ideas with
the project maintainers. Let us discuss the possibilities with you so that we make sure your contribution goes in the
right direction and aligns with the project's standards, intentions and roadmap.

Please understand that *not all contributions will be accepted and merged into the project's repositories*. Talking
about your planned contributions with the project maintainers before creating pull requests can maximize the
possibility of your contributions being accepted.


## Use of AI Tools

We accept contributions made with the help of AI tools, such as coding agents, but they must be carefully reviewed by
a human, who remains accountable for them: you must understand everything you submit, be able to explain it and
answer questions about it, and have the right to contribute it under the Contributor License Agreement, as with any
other contribution.

Contributions submitted by accounts controlled by autonomous AI agents or bots are not accepted, and such accounts
will be permanently banned.


## Signing the Contributor License Agreement

Before we accept a non-trivial patch or pull request, we will need you to sign a **Contributor License Agreement**.

There are two versions of the CLA:

- **Individual CLA**: for individuals acting on their own behalf, i.e. not being backed by any company or government,
  and not making their contributions under the effect of any contracts, agreements or laws that could allow their
  employer (or any other entity) to claim any rights over their contribution.
- **Corporate CLA**: for corporate entities allowing some of their employees to contribute to Thymeleaf on the
  entity's behalf.

For more information on the CLA and the (very easy) process involving this step, please have a look at the
[Thymeleaf CLA repository][cla].


## Conventions and Housekeeping

### General Guidelines

- Obviously, **your code must both compile and work correctly**.
- All your code should be easy to read and understand by a human. The same requirement applies to documentation.
- There should be no compilation warnings.
- Unless for specific artifacts such as documentation translations, all code, comments, documentation, names of
  classes and variables, log messages, etc. must be **in English**.
- All contributed files must include the standard Thymeleaf copyright header.
- Maximum recommended line length is 120 characters. This is not strictly enforced.
- Indentation should be made with 4 spaces, not tabs. Line feeds should be UNIX-like (`\n`).
- All source files should be pure ASCII, except `.properties` files, which should be ISO-8859-1.
- Comments should explain the non-obvious decisions taken in the code (why it is written the way it is), not repeat
  what it does.
- You shall add yourself as _author_ (e.g. Javadoc `@author`) to any files that you create or modify substantially
  (more than cosmetic changes).
- Write tests for any new functionality, and a regression test for every bug fixed.
- Changes in behavior must come with the matching changes in the documentation.

### Specific Java Code Guidelines

- All your code should compile and run in the current minimum Java version of the project.
- All your code should follow the Java Code Conventions regarding variable/method/class naming.
- Number autoboxing and/or autounboxing is forbidden.
- Every class should define a constructor, even if it is the no-argument constructor, and include a call to
  `super()`.
- All method parameters should be declared as `final` so that they cannot be changed or reassigned in the method.
- All non-nullable parameters in public methods should be first validated for non-nullity inside the code.
- Existing Javadoc must be maintained along with performed changes. All new public classes and methods should have
  Javadoc.

### HTML and XML Guidelines

- All tags, CSS styles, file names, etc. must be **in English**.
- Lower case should be preferred for HTML and XML artifacts. The only exceptions are `DOCTYPE` and `CDATA` clauses.
- Unless a test needs otherwise, all HTML code should be XML-valid (all tags closed, attribute values quoted, etc.).
- Indentation should be made with 4 spaces, not tabs.


## Documentation and Articles

The following only applies to documentation and articles meant to be published at the Thymeleaf website.

- Topic and text structure must first be discussed and agreed upon with the project maintainers.
- Your name will be displayed as *author* of any documentation or articles you create.
- Project maintainers may edit and make small changes to your texts, of which you will be informed, before
  publishing them.
- Format and visual styles must adhere to the Thymeleaf website standards, of which you will be informed by the
  project maintainers.


[cla]: https://github.com/thymeleaf/thymeleaf-org/blob/CLA_CURRENT/CLA/
[code-of-conduct]: https://github.com/thymeleaf/.github/blob/main/CODE_OF_CONDUCT.md
[stackoverflow]: https://stackoverflow.com
[stackoverflow-thymeleaf]: https://stackoverflow.com/tags/thymeleaf
