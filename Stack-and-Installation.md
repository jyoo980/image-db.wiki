At its core, `image-db` is a barebones image/image metadata repository that priorities easy extensibility and minimal dependencies over a complete feature set. This page serves as a brief overview of the `image-db` stack.

# Technologies Used

| Component | Name    | Rationale                                                                                                                             |
|-----------|---------|---------------------------------------------------------------------------------------------------------------------------------------|
| Language  | Scala   | Easy concurrency with the `Future` library. Powerful language abstractions that negate the need for boilerplate. Rich expressiveness. Immutability-by-default enables the elimination of a class of errors. |
| Database  | MongoDB | Quick to get up-and-running, ergonomic API and interoperability with Scala. Can scale if needed in the future.                        |

# Frameworks

TODO