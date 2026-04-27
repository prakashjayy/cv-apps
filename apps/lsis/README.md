## linear shift invariance system (LSIS)

> A system `H` is **linear** if it satisfies superposition: `H[af(x) + bg(x)] = aH[f(x)] + bH[g(x)]` for any scalars `a`, `b`.

> It is **shift-invariant** if a shift in the input produces an equal shift in the output: `H[f(x − x₀)] = g(x − x₀)` where `g(x) = H[f(x)]`.

> An LSI system is fully characterized by its impulse response `h(x)`, and its output is the convolution `g(x) = (f * h)(x) = ∫ f(τ) h(x − τ) dτ`.
