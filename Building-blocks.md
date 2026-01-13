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
defmodule MyModule do
def fun(a, b \\ 1, c, d \\ 2) do
a + b + c + d
end
end
```

Always keep in mind that default values generate multiple functions of the same name
with different arities. So the previous code generates three functions: MyModule.fun/2,
MyModule.fun/3, and MyModule.fun/4.
Because arity distinguishes multiple functions of the same name, it’s not possible
to have a function accept a variable number of arguments. There is no counterpart of
C’s ... or JavaScript’s arguments.



# Function visibility

When you define a function using the def macro, the function is made public: it can
be called by anyone else. In Elixir terminology, it’s said that the function is exported.
You can also use the defp macro to make the function private. A private function can
be used only inside the module it’s defined in. 

```elixir
defmodule TestPrivate do
def double(a) do
sum(a, a)
end
defp sum(a, b) do
a + b
end
end
```
# Module attributes
The purpose of module attributes is twofold: they can be used as compile-time con-
stants, and you can register any attribute, which can be then queried in runtime


```elixir

iex(1)> defmodule Circle do
@pi 3.14159
def area(r), do: r*r*@pi
def circumference(r), do: 2*r*@pi
end
iex(2)> Circle.area(1)
3.14159
iex(3)> Circle.circumference(1)
6.28318
```

Moreover, an attribute can be registered, which means it will be stored in the gener-
ated binary and can be accessed in runtime. Elixir registers some module attributes
by default. For example, the attributes @moduledoc and @doc can be used to provide
documentation for modules and functions:


```elixir
defmodule Circle do
@moduledoc "Implements basic circle functions"
@pi 3.14159
@doc "Computes the area of a circle"
def area(r), do: r*r*@pi
@doc "Computes the circumference of a circle"
def circumference(r), do: 2*r*@pi
end
```


# TYPE SPECIFICATIONS

Type specifications (often called typespecs) are another important feature based on
attributes. 

```elixir
defmodule Circle do
@pi 3.14159
@spec area(number) :: number
def area(r), do: r*r*@pi
@spec circumference(number) :: number
def circumference(r), do: 2*r*@pi
end
```
Here you use the @spec attribute to indicate that both functions accept and return a
number.


# Atoms
Atoms are literal named constants. They’re similar to symbols in Ruby or enumera-
tions in C/C++. Atom constants start with a colon character, followed by a combina-
tion of alphanumerics and/or underscore characters:
:an_atom
:another_atom


