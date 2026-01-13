Welcome to the elixir-pratice wiki!


# Pipeline
 `-5 |> abs |> Integer.to_string |> IO.puts`

> This code is transformed at compile time into the following:
> iex(6)> IO.puts(Integer.to_string(abs(-5)))