## Oceananigans installation is "often" simple

Sure, Oceananigans is "easy to use", but is it "easy to install"?
In the majority of cases, installing Oceananigans "just" requires [installing Julia](https://julialang.org/downloads/), starting Julia, and typing

```julia
julia> using Pkg

julia> Pkg.add("Oceananigans")
```

(For more information about installing packages in Julia, see the [`Pkg` documentation](https://docs.julialang.org/en/v1/stdlib/Pkg/).)

For the rest of us --- users who are new to Julia, users with non-standard hardware, or users who are simply new to text editing Unicode characters --- this wiki page is for you.

## Installing Julia

Most users are able to [install Julia by downloading a pre-built binary](https://julialang.org/downloads/).
If a pre-built binary is not available for your system (for example, if you're on a [POWER9](https://en.wikipedia.org/wiki/POWER9) system), you may need to [build Julia from source](https://github.com/JuliaLang/julia#building-julia).
But don't worry --- building Julia from source is often as painless as downloading a pre-built binary.

## Programming in Julia

Once you install Julia you will likely benefit from learning some of the basic aspects of programming in Julia before using Oceananigans.
The internet abounds with resources and tutorials for getting started with Julia --- we recommend starting [here](https://julialang.org/learning/getting-started/)!

## Editing text files

If you're totally new to programming, we recommend editing text with [VSCode](https://code.visualstudio.com/) and using the [VSCode extension for Julia](https://code.visualstudio.com/docs/languages/julia).

There's also [unicode and Julia syntax support for `vim`](https://github.com/JuliaEditorSupport/julia-vim).