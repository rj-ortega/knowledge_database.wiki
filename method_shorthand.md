## Turning your methods to "{}" and "&:"

As I write code I always try to refactor as opposed to having it be one big task later on. One of the things I keep in mind is how easy to understand my code is, does it smell? ie can I look at a line of code or at a method and know exactly what it's doing at a glimpse or is it a puzzle to solve? Not that there's anything wrong with puzzles, I love puzzles, just not while I'm looking at my code.

My previous post was about shorthand for <a href="https://github.com/rj-ortega/knowledge_database/wiki/if_shorthand">if statements</a> but this time I would like to focus on method shorthand. Basically, the goal of shorthand is to make your code easier to read, the intent clear. What you don't want is to use shorthand to make 5 lines of code into 1 thinking that'd make it more compact but instead adding unnecessary complexity.

The first way of shortenning your methods is simply a change of syntax using brackets instead of "do"s and "end"s, whereas the second way uses an operator that may seem complicated at first, but hopefully it'll make sense by the end.

### Brackets {}

Take the following method as an example, assuming we have an array of float numbers and we want to run an enumerator on the array to turn the numbers into integers:

```
numbers = [3.4, 5.5, 8.6]

numbers.map do |number|
    number.round
end

=>[3, 6, 9]
```

A simple method like that can be shorthanded into:

```
numbers.map { |number| number.round}

=>[3, 6, 9]
```

As you can see, we shortened three lines into just one. The intention is clear and it's a bit more compact as well. Keep in mind, if you're doing multiple things in your operator and they're not simple chain methods, then I would stick with the regular do/end syntax.

### &: Symbol#to_proc

Ok, now on to the more complicated stuff. Or, if you prefer, just start using the previous syntax and don't worry about this more complex shorthand yet.

![IT Walk Away](https://github.com/rj-ortega/knowledge-database/assets/walk_away.mp4)


First let's talk about `&:`. This is actually Symbol#to_proc, meaning there are two things going on here. The `&` operator takes the operand and calls the `to_proc` method on it. The `:` is just referring to the symbol of whatever follows.

If we look at the previous example, it can also be written as:

`numbers.map(&:round)`

The `&` in this case is sending the message to numbers (in this example) and telling it that for each one, call (or proc) the method `round` to each element. The `:` part is calling the symbol of the method referencing the unique instance of it. So, putting both together, we have the symbol round that we want to use as a proc on each one, thanks to the enumerator method. 

What if you make your own method, can you use the same shorthand in that case? Well sure you can! This way though, you have to call to proc in the expression and pass that block in the shorthand.

```
round_it = Proc.new { |number| number.round }

numbers.map(&round_it)

=>[3, 6, 9]
```

Obviously this method is redundant since the `round` method already exists in ruby but I'm just using it as an example of another way to use the shorthand. If anything, at least you'll understand it if you see it in the wild.

<a href="https://stackoverflow.com/questions/2259775/what-do-you-call-the-operator-in-ruby">This</a> is the thread that helped me understand the &: operators better if I wasn't clear enough for you 😅

Happy coding.