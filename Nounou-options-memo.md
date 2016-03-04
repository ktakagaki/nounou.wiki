Problem: to specify options with specific option class objects. These option class objects can include things like `Opt.Automatic`, which will instantiate with a different default, based on the other options specified.
For example, the default `windowLength` setting may be different for a different analysis method.

Alternative: use named parameters, with allowed `Opt.Default` values, which will implicitly instantiate?
(drawback to this is that it would be difficult to call from plain old java code).

[Optional parameters](http://www.scala-lang.org/old/node/12385)
[Scala null default with getOrElse](http://stackoverflow.com/questions/9727401/scala-default-parameters-and-null)
[Opt or none](http://stackoverflow.com/questions/4199393/are-options-and-named-default-arguments-like-oil-and-water-in-a-scala-api)

[Named parameters in Java](https://javax0.wordpress.com/2014/08/27/named-parameters-in-java/)
[Not really named parameters in Java](http://www.artima.com/weblogs/viewpost.jsp?thread=118828)