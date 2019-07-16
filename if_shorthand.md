# If Statements Shorthand

Written Mon July 15th, 2019

As I write code one thing I try to remember is to keep my code short and simple. Refactoring doesn't have to be this painful task when you finish your code, by keeping this practice in mind as you go along it keeps things easy to read and, in turn, it lets you look at past code and know your previous intentions better. There are a few ways to do this, but in this post I'll focus on `if` statements, next time I'll go into method's shorthand.

So, to start with let me point out that you only want to do these shorthand refactors if your `if` statements are short. How short? I'll leave that up to your own judgment, but you don't want complex code that will make it too hard to read or too long that you forget the case statement to begin with. So, let's get into it with some examples so you can start putting these into practice!

In all the following cases the puts is `"array empty"`
### `if` `then`
In this case, we have a simple conditional statement. If some condition returns true, then run the next code, otherwise, ignore it. For example:

```array = []

if array.empty?
  puts "array empty"
end```

This is the same as writing:

`puts "array empty" if array.empty?`

### `if`, `then`
This is also called a ternary operator, which is found in some other languages. If we continue with the same example:

```if array.empty?
  puts "array empty"
else
  puts "things in array" 
end```

This is the same as writting: 

`array.empty? ? puts("array empty") : puts("things in array")`

### Bonus! `unless`
So what about `unless`? Basically, I see it as the opposite of `if` i.e. `if not`. Let's put that into an example:

unless array.any?
  puts "array empty"
end

puts "array empty" unless array.any?

Side note: Don't use `else` with `unless`, it's basically a double negative and who doesn't dislike those?


