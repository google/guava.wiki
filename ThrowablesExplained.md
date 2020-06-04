# Throwables

<!-- TODO: rewrite with more examples -->

Guava's [`Throwables`] utility can frequently simplify dealing with exceptions.

## Propagation

Sometimes, when you catch an exception, you want to throw it back up to the next
try/catch block. This is frequently the case for `RuntimeException` or `Error`
instances, which do not require try/catch blocks, but can be caught by try/catch
blocks when you don't mean them to.

Guava provides several utilities to simplify propagating exceptions. For
example:

```java
try {
  someMethodThatCouldThrowAnything();
} catch (IKnowWhatToDoWithThisException e) {
  handle(e);
} catch (Throwable t) {
  Throwables.throwIfInstanceOf(t, IOException.class);
  Throwables.throwIfInstanceOf(t, SQLException.class);
  Throwables.throwIfUnchecked(t);
  throw new RuntimeException(t);
}
```

Here are quick summaries of the propagation methods provided by Guava:

| Signature                            | Explanation                           |
| :----------------------------------- | :------------------------------------ |
| [`void                               | Throws `throwable` as-is only if it   |
: propagateIfPossible(Throwable,       : is a `RuntimeException`, an `Error`,  :
: Class<X extends Throwable>) throws   : or an `X`.                            :
: X`]                                  :                                       :
| [`void throwIfInstanceOf(Throwable,  | Propagates the throwable as-is, if    |
: Class<X extends Exception>) throws   : and only if it is an instance of `X`. :
: X`]                                  :                                       :
| [`void throwIfUnchecked(Throwable)`] | Throws `throwable` as-is only if it   |
:                                      : is a `RuntimeException` or an         :
:                                      : `Error`.                              :

NOTE: We deprecated [`Throwables.propagate(Throwable)`] in v20.0.
[Read about why](https://github.com/google/guava/wiki/Why-we-deprecated-Throwables.propagate).

## Causal Chain

Guava makes it somewhat simpler to study the causal chain of an exception,
providing three useful methods whose signatures are self-explanatory:

*   [`Throwable getRootCause(Throwable)`]
*   [`List<Throwable> getCausalChain(Throwable)`]
*   [`String getStackTraceAsString(Throwable)`]

[`Futures.get`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/util/concurrent/Futures.html#getUnchecked-java.util.concurrent.Future-
[`List<Throwable> getCausalChain(Throwable)`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#getCausalChain-java.lang.Throwable-
[multicatch]: http://docs.oracle.com/javase/7/docs/technotes/guides/language/catch-multiple.html
[`String getStackTraceAsString(Throwable)`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#getStackTraceAsString-java.lang.Throwable-
[`Throwable getRootCause(Throwable)`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#getRootCause-java.lang.Throwable-
[`Throwables`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html
[`Throwables.propagate(Throwable)`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#propagate-java.lang.Throwable-
[`void propagateIfPossible(Throwable, Class<X extends Throwable>) throws X`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#propagateIfPossible-java.lang.Throwable-java.lang.Class-
[`void throwIfInstanceOf(Throwable, Class<X extends Exception>) throws X`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#throwIfInstanceOf-java.lang.Throwable-java.lang.Class-
[`void throwIfUnchecked(Throwable)`]: http://google.github.io/guava/releases/snapshot/api/docs/com/google/common/base/Throwables.html#throwIfUnchecked-java.lang.Throwable-
