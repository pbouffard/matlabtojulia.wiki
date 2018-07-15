# `matlab.addons.toolbox.installToolbox` Install toolbox file

In Julia, enter the Pkg REPL-mode by entering `]` at the start of a command line. In Pkg mode, `add NameOfPackage` will install a package named `NamedOfPackage`. See [Adding packages](https://docs.julialang.org/en/latest/stdlib/Pkg/#Adding-packages-1.) in the Julia manual.

The rough equivalent of a MATLAB toolbox in Julia is a [package](https://docs.julialang.org/en/latest/stdlib/Pkg/).

Example (after hitting the `]` key):
```
(v0.7) pkg> add DifferentialEquations
 Resolving package versions...
 Installed RecursiveArrayTools ───────── v0.16.3
 Installed QuadGK ────────────────────── v2.0.0
 Installed Parameters ────────────────── v0.9.0
...
Installed ForwardDiff ───────────────── v0.7.5
 Installed DiffEqOperators ───────────── v2.0.2
  Updating `~/.julia/environments/v0.7/Project.toml`
  [0c46a032] + DifferentialEquations v4.5.0
  Updating `~/.julia/environments/v0.7/Manifest.toml`
  [7d9fca2a] + Arpack v0.1.4
  [aae01518] + BandedMatrices v0.4.0
...
 [81def892] + VersionParsing v1.1.1
  [10745b16] + Statistics 
  [4607b0f0] + SuiteSparse 
  Building Rmath ───────────→ `~/.julia/packages/Rmath/ewAF/deps/build.log`
  Building RandomNumbers ───→ `~/.julia/packages/RandomNumbers/D1P7/deps/build.log`
...
 Building SymEngine ───────→ `~/.julia/packages/SymEngine/Vmfa/deps/build.log`
  Building Sundials ────────→ `~/.julia/packages/Sundials/ytBb/deps/build.log`

(v0.7) pkg> 
```
