# Detailed installation instructions for Oceananigans.jl

Sure, Oceananigans is "easy to use", but is it "easy to install"?
In the majority of cases, installing Oceananigans "just" requires [installing Julia](https://julialang.org/downloads/), starting Julia, and typing

```julia
julia> using Pkg

julia> Pkg.add("Oceananigans")
```

(For more information about installing packages in Julia, see the [`Pkg` documentation](https://docs.julialang.org/en/v1/stdlib/Pkg/).)

For the rest of us --- users who are new to Julia, users with non-standard hardware, or users who are simply new to text editing Unicode characters --- this wiki page is for you.