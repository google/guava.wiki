# Preconditions

Guava provides a number of precondition checking utilities in the
[`Preconditions`] class. We strongly recommend static importing these APIs.

Each method has three variants:

1.  No extra arguments. Any exceptions are thrown without error messages.
2.  An extra `Object` argument. Any exception is thrown with the error message
    `object.toString()`.
3.  An extra `String` argument, with an arbitrary number of additional `Object`
    arguments. This behaves something like printf, but for GWT compatibility and
    efficiency, it only allows `%s` indicators.
    *   Note: `checkNotNull`, `checkArgument` and `checkState` have a large
        number of overloads taking combinations of primitive and `Object`
        parameters rather than a varargs array &mdash; this allows calls such as
        those above to avoid both primitive boxing and varargs array allocation
        in the vast majority of cases.

Examples of the third variant:

```java
checkArgument(numChildren >= 0, "numChildren (%s) cannot be negative", numChildren);
checkArgument(i < j, "Expected i < j, but %s >= %s", i, j);
```

| Signature (not including   | Description           | Exception thrown on failure |
: extra args)                :                       :                             :
| :------------------------- | :-------------------- | :-------------------------- |
| [`checkArgument(boolean)`] | Checks that the       | `IllegalArgumentException`  |
:                            : `boolean` is `true`.  :                             :
:                            : Use for validating    :                             :
:                            : arguments to methods. :                             :
| [`checkNotNull(T)`]        | Checks that the value | `NullPointerException`      |
:                            : is not null. Returns  :                             :
:                            : the value directly,   :                             :
:                            : so you can use        :                             :
:                            : `checkNotNull(value)` :                             :
:                            : inline.               :                             :
| [`checkState(boolean)`]    | Checks some state of  | `IllegalStateException`     |
:                            : the object, not       :                             :
:                            : dependent on the      :                             :
:                            : method arguments. For :                             :
:                            : example, an           :                             :
:                            : `Iterator` might use  :                             :
:                            : this to check that    :                             :
:                            : `next` has been       :                             :
:                            : called before any     :                             :
:                            : call to `remove`.     :                             :
| [`checkElementIndex(int    | Checks that `index`   | `IndexOutOfBoundsException` |
: index, int size)`]         : is a valid *element*  :                             :
:                            : index into a list,    :                             :
:                            : string, or array with :                             :
:                            : the specified size.   :                             :
:                            : An element index may  :                             :
:                            : range from 0          :                             :
:                            : inclusive to `size`   :                             :
:                            : **exclusive**. You    :                             :
:                            : don't pass the list,  :                             :
:                            : string, or array      :                             :
:                            : directly; you just    :                             :
:                            : pass its              :                             :
:                            : size.<br>Returns      :                             :
:                            : `index`.              :                             :
| [`checkPositionIndex(int   | Checks that `index`   | `IndexOutOfBoundsException` |
: index, int size)`]         : is a valid *position* :                             :
:                            : index into a list,    :                             :
:                            : string, or array with :                             :
:                            : the specified size. A :                             :
:                            : position index may    :                             :
:                            : range from 0          :                             :
:                            : inclusive to `size`   :                             :
:                            : **inclusive**. You    :                             :
:                            : don't pass the list,  :                             :
:                            : string, or array      :                             :
:                            : directly; you just    :                             :
:                            : pass its              :                             :
:                            : size.<br>Returns      :                             :
:                            : `index`.              :                             :
| [`checkPositionIndexes(int | Checks that `start`   | `IndexOutOfBoundsException` |
: start, int end, int        : and `end` are both in :                             :
: size)`]                    : the range `[0, size]` :                             :
:                            : (and that `end` is at :                             :
:                            : least as large as     :                             :
:                            : `start`). Comes with  :                             :
:                            : its own error         :                             :
:                            : message.              :                             :

We preferred rolling our own preconditions checks over e.g. the comparable
utilities from Apache Commons for a few reasons. Briefly:

*   After static imports, the Guava methods are clear and unambiguous.
    `checkNotNull` makes it clear what is being done, and what exception will be
    thrown.
*   `checkNotNull` returns its argument after validation, allowing simple
    one-liners in constructors: `this.field = checkNotNull(field);`.
*   Simple, varargs "printf-style" exception messages. (This advantage is also
    why we recommend continuing to use `checkNotNull` over
    [`Objects.requireNonNull`])

We recommend that you split up preconditions into distinct lines, which can help
you figure out which precondition failed while debugging. Additionally, you
should provide helpful error messages, which is easier when each check is on its
own line.

[`Preconditions`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html
[`checkArgument(boolean)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkArgument(boolean)
[`checkNotNull(T)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkNotNull(T)
[`checkState(boolean)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkState(boolean)
[`checkElementIndex(int index, int size)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkElementIndex(int,int)
[`checkPositionIndex(int index, int size)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkPositionIndex(int,int)
[`checkPositionIndexes(int start, int end, int size)`]: https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/base/Preconditions.html#checkPositionIndexes(int,int,int)
[`Objects.requireNonNull`]: https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Objects.html#requireNonNull(java.lang.Object,java.lang.String)
