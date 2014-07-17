## To be considered while porting Akka to Akka.NET
- Be .NET idiomatic, e.g. do not port `Duration` or `Future`, use `Timespan` and `Task<T>`
- Stay as close as possible to the original JVM implementation
- Do not add features that does not exist in JVM Akka into the core Akka.NET framework

## Coding conventions
- Use the default Resharper guidelines for code
  - Member fields start with `_`
  - TODO.. Anyone got a complete list for this?
- 
-  