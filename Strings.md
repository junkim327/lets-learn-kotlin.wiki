## Strings
In Kotlin, strings are character arrays. That means elements of a string can be accessed by the indexing operation.
```kotlin
val s = "lovely"
println(s[0]) // prints "l"
println(s[2]) // prints "v"
println(s[4]) // prints "l"
```
We can also use a for-loop to iterate over the string.
```kotlin
for (c in s) {
    print("$c ") // String concatenation using string template.
}
// prints l o v e l y
```