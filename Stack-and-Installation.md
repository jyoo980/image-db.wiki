At its core, `image-db` is a barebones image/image metadata repository that priorities easy extensibility and minimal dependencies over a complete feature set. This page serves as a brief overview of the `image-db` stack.

# Dependencies

* [Scala 2.13+](https://www.scala-lang.org/)
* [JDK 11+](https://www.oracle.com/ca-en/java/technologies/javase-jdk11-downloads.html)
* [sbt (Simple build tool)](https://www.scala-sbt.org/)
* [MongoDB Community Edition](https://www.mongodb.com/)

# Technologies Used

| Component | Name    | Rationale                                                                                                                             |
|-----------|---------|---------------------------------------------------------------------------------------------------------------------------------------|
| Language  | Scala   | Easy concurrency with the `Future` library. Powerful language abstractions that negate the need for boilerplate. Rich expressiveness. Immutability-by-default enables the elimination of a class of errors. |
| Database  | MongoDB | Quick to get up-and-running, ergonomic API and interoperability with Scala. Can scale if needed in the future.                        |

# Frameworks

| Component     | Name      | Rationale                                                                                                                                                                                                       |
|---------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Web framework | Scalatra  | Easy interoperablity with JavaScript (for future frontend work). Lightweight, considered to be a "micro"  web framework. Proven in production; used by Netflix, the BBC, and more. Rich existing documentation. |
| Testing       | ScalaTest | The de-facto testing framework for Scala. Enables rich BDD-type assertions.                                                                                                                                     |

# Tradeoffs

I used a local instance of MongoDB as opposed to the cloud offering (Atlas). This would require me to work on synchronization/replication issues if I wanted to host more than once instance at a time. Although it's not a slouch by any means, Scala isn't as popular as Java or other languages, might introduce issues in developer productivity if more developers join the project.