ProbDiv is a stochastic rhythm generater where you can assign probability to different clock divisions. It takes inspiration from the rhythm section of the [Stochastic Inspiration Generator](https://www.modulargrid.net/e/stochastic-instruments-stochastic-inspiration-generator), except it uses clock dividers instead of note divisions. You can also capture a loop based on the probability settings with anywhere between 1 and 32 steps. It can be used by itself or with [[ProbMeloD]], which it will automatically link to.

There are four clock dividers that can be given probability, `/1`, `/2`, `/4`, and `/8`. Each time a clock divider triggers, a new one is selected based on the probability settings for each divider. If all dividers have a probability of 0, nothing will be selected and no clocks will be output.

## Controls

* Digital Ins: Digital 1 clocks the current selected divider, and Digital 2 resets the divider or loop
* CV Ins: CV1 sets the loop length, CV2 reseeds the loop using the current probability values (when signal > 2.5v)
* Outputs: A/C is the divided clock, B/D is clock pulses that are skipped when a divider > `/1` is active
* Encoder Push: Cycles the cursor between clock divisions and the loop length
* Encoder Turn: Changes probability for division, enable/disable loop and change loop length

## Probabilities

Probabilities are defined as weights from 0-10 for choosing a specific division. For example, if you only have a probability set for `/1` it will always be selected no matter the probability. Or if you have a probability 10 for both `/1` and `/2`, it will be a 50/50 chance of either division being selected. Probability value can be thought of as the number of raffle tickets entered for each divider when it’s time to pick a new one, which is any time the currently selected divider finishes its division. 

## Looping

Loop can be enabled by setting the loop length > 0. Once loop has been activated, an entire 32 step sequence of divisions will be generated based on the current settings. The length will use a subset of this sequence. If the final division in the sequence goes beyond 32 steps it will get cut off. 

Changing any of the probabilities while loop is enabled will generate a new loop using the new values. Loops are non-deterministic, so changing a probability and then changing it back will still result in a new loop. Changing loop length will not result in a new loop. A voltage of 2.5 or greater on CV2 will reseed the loop (if enabled) and a trigger on Digital 1 will reset the loop (if enabled)

## Pairing with ProbMeloD

If ProbDiv and [[ProbMeloD]] are loaded in each hemisphere, they will automatically link. Clock division outputs from ProbDiv will automatically trigger ProbMeloD, and ProbMeloD will capture a loop when ProbDiv is looping as well. When used together they can be treated as a whole probabilistic sequencer!

