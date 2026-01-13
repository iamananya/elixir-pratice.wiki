Welcome to the elixir-pratice wiki!


# Pipeline
 `-5 |> abs |> Integer.to_string |> IO.puts`

> This code is transformed at compile time into the following:
> iex(6)> IO.puts(Integer.to_string(abs(-5)))

More generally, the pipeline operator places the result of the previous call as the first
argument of the next call. So the following code
prev(arg1, arg2) |> next(arg3, arg4)
is translated at compile time to
next(prev(arg1, arg2), arg3, arg4)
Arguably, the pipeline version is more readable because the sequence of execution is
read from left to right. The pipeline operator looks especially elegant in source files,
where you can lay out the pipeline over multiple lines, which makes the code read like
prose:


NOTE Multiline pipelines don't work in the shell

# Function arity

> Arity is a fancy name for the number of arguments a function receives.

The function Rectangle.area receives two arguments, so it’s said to be a function of
arity 2. In the Elixir world, this function is often called Rectangle.area/2, where the
/2 part denotes the function’s arity.

Note: wo functions act completely differently. The name might be
overloaded, but the arities differ, so we talk about them as two distinct functions, each
having its own implementation.


You can set the defaults for any combination of arguments:

```elixir
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

Always keep in mind that default values generate multiple functions of the same name
with different arities. So the previous code generates three functions: MyModule.fun/2,
MyModule.fun/3, and MyModule.fun/4.
Because arity distinguishes multiple functions of the same name, it’s not possible
to have a function accept a variable number of arguments. There is no counterpart of
C’s ... or JavaScript’s arguments.



***
