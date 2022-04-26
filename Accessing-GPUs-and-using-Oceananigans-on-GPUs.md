## GP-what?

One of Oceananigans' greatest powers is its ability to run on graphical processing units (GPUs).
It's not uncommon to obtain speed-ups between 100x and 400x on
a research-grade NVidia GPU such as a [Titan V](https://www.nvidia.com/en-us/titan/titan-v/) or [V100](https://www.nvidia.com/en-us/data-center/v100/) over a single CPU.
These kind of speed-ups are most likely for "large-ish" problems with more than 1,000,000 grid
points, or resolutions of roughly 128x128x64 and greater.
We also often see greater speed-ups as the "complexity" of the model tendency calculations increases ---
which occurs when using higher-order advection schemes, nonlinear equations of state, immersed boundaries,
and many turbulence closures at the same time.
For many pricing models on clusters or Google Cloud, all this means that GPU simulations end up being
_cheaper_ and consume _less energy_ than CPU simulations, and that makes everyone happy.

See the [performance benchmarks](https://clima.github.io/OceananigansDocumentation/stable/appendix/benchmarks/)
for more information about Oceananigans performance on CPUs and GPUs.

## Using GPUs

The biggest obstacle to using a GPU is finding one and installing CUDA.
Once that's done, all that's left is to build our grid on the GPU; for example:

```julia
using Oceananigans
grid = RectilinearGrid(GPU(), size=(128, 128, 64), x=(0, 1), y=(0, 1), z=(0, 1))
```

For more details about using Oceananigans on GPUs, see [the documentation](https://clima.github.io/OceananigansDocumentation/stable/model_setup/grids/).

## Fast GPUs and slow GPUs

At the moment only Nvidia GPUs are supported (but we hope that AMD GPUs will be supported in the future).
Generally speaking, the GPUs shipped with most laptops (for example) do not outperform their associated CPUs for Oceananigans calculations.
Speedups are usually obtained only with "research-grade" Nvidia GPUs like the [K80](https://www.nvidia.com/en-gb/data-center/tesla-k80/), [P100](https://www.nvidia.com/en-us/data-center/tesla-p100/), [Titan V](https://www.nvidia.com/en-us/titan/titan-v/), [V100](https://www.nvidia.com/en-us/data-center/v100/), or the [A100](https://www.nvidia.com/en-us/data-center/a100/) (for the fortunate souls with access to an A100).
In addition, some users have reported decent performance for high-end gaming-oriented GPUs from the GeForce or Quadro line of Nvidia gaming GPUs, especially when running single-precision models.

_**Note:** if your experience differs from the guidelines above, or if you have more detailed information about the performance of Oceananigans on certain Nvidia GPUs, don't hesitate to update this wiki or let us know in the [Discussions](https://github.com/CliMA/Oceananigans.jl/discussions)!_

## Accessing GPUs

Users in the academic community have a few options for obtaining access to Nvidia GPUs:

* Drop $15k and [buy an A100](https://store.c3aero.com/products/pny-nvidia-a100-datacenter-graphic-card-80-gb-gddr6?variant=39457941225568&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gclid=Cj0KCQjw6pOTBhCTARIsAHF23fJz0p8Imk8GYPyts7u7S5zx75A6OcxVeP91VYjzGXtySyN_aRwpZFMaAg48EALw_wcB) for yourself. But actually, the [Titan V](https://www.amazon.com/NVIDIA-TITAN-VOLTA-12GB-VIDEO/dp/B078G1VHYN) is a great deal too.
* Check whether high-performance computing resources available in your region include GPU capability. For example, if you're based in the United States, you can apply for time on [XSEDE](https://www.xsede.org/) computers to obtain access to GPUs.
* Purchase GPU time through [Google Cloud](https://cloud.google.com/pricing?utm_source=google&utm_medium=cpc&utm_campaign=na-US-all-en-dr-skws-all-all-trial-p-dr-1011347&utm_content=text-ad-none-any-DEV_c-CRE_532163015943-ADGP_Desk%20%7C%20SKWS%20-%20PHR%20%7C%20Txt%20~%20Cloud_Price-KWID_43700064911462718-aud-388092988201%3Akwd-320240120316&utm_term=KW_cloud%20price-ST_cloud%20price&gclid=Cj0KCQjw6pOTBhCTARIsAHF23fJ0OOSFcfkjcSpOkFCfzS7h0WbAQKZWFu5j5OjouNWs5-Tw8-VRWYMaAm8CEALw_wcB&gclsrc=aw.ds) or [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html).
* See the [Julia on Google Colab: Free GPU-Accelerated Shareable Notebooks](https://discourse.julialang.org/t/julia-on-google-colab-free-gpu-accelerated-shareable-notebooks/15319)
post on the Julia Discourse.
* [Code Ocean](https://codeocean.com/)'s
[GPU support](https://help.codeocean.com/en/articles/1053107-gpu-support) provides access to Tesla K80 GPUs.