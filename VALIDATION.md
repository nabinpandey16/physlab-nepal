# Scientific validation protocol

This protocol defines future release gates; it is not evidence that existing modules passed.

For each experiment record the source commit, reviewer, date, governing equations, SI units, assumptions, valid parameter ranges and numerical method. Include reproducible expected versus actual values, tolerances justified before testing, and pass/fail results.

## Minimum benchmark cases
| Module | Benchmark |
|---|---|
| Lloyd's mirror | Ideal phase reversal produces a dark zero-path-difference fringe; paraxial fringe spacing is approximately wavelength times screen distance divided by effective source separation. |
| Differential amplifier | For an ideal linear differential model, output is proportional to input difference; equal inputs yield zero differential output. Check supply saturation if modeled. |
| Parallel RLC | For ideal parallel R, L and C, susceptance vanishes at angular frequency 1/sqrt(LC); impedance is R there. Other circuit topologies require their own equations. |
| JK flip-flop | On the specified active clock edge: 00 holds, 01 resets, 10 sets, 11 toggles. Test initial state and clock behavior. |

## Release checklist
- Check dimensions, signs, limiting cases and invalid inputs.
- Compare analytical and numerical predictions across a parameter grid.
- Check convergence if numerical discretization is used.
- Test mobile controls, keyboard access and plot labels.
- Record limitations and compare with measured laboratory data where available.
- Obtain independent physics review before labeling a module independently validated.

Status labels: prototype, self-tested, independently reviewed. Do not infer educational effectiveness from numerical accuracy. Student studies require appropriate consent and institutional ethics review where applicable.
