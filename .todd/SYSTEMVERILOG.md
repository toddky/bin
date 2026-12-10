# SystemVerilog Coding Guidelines

SystemVerilog-specific rules for synthesizable RTL. The cross-language rules live in CODE_REVIEW.md and are not repeated here.

## Combinational And Sequential Blocks

- Declare a variable made inside a `begin`/`end` block of `always_comb` as `automatic`. Without it, some synthesis front ends treat the variable as static and build a combinational loop that simulation does not show.
- Drive each register from exactly one `always_ff` block. Some simulators only warn about a register with two drivers, and synthesis rejects it.
- Don't give a register its start value with a declaration initializer (`logic count = 0;`) or an `initial` block. Reset it, so the built design starts the way the simulated one does.
- Don't put different logic behind a synthesis-only or simulation-only guard. What is simulated is what is built.

## State Machines And Handshakes

- Before leaving a state one cycle sooner, list every signal the later states read, and show each one is valid one cycle sooner. A valid flag that rises in the same cycle does not prove the data register has loaded.
- Before removing an idle cycle, find every reader of each shared register in that cycle. A cycle that looks dead in one state machine is often the cycle another one uses to read that register.
- When a change depends on an outside interface that can answer in a varying number of cycles, such as a memory or a bus with wait states, simulate it at more than one latency.

## Timing

- Synthesis merges identical flops, so copies made to cut fanout can vanish. After copying a flop, check the flop count in the synthesis report.
- When select lines can never be high together, write a flat AND-OR select, not a chained ternary (`first ? a : second ? b : 0`). Add an assertion that at most one select is high.
- Don't count on `+` to give a fast adder for a wide sum on the critical path. Read the mapped path, and write an explicit prefix adder if the tool built a ripple chain.
- When a value is stable long before it is used, compute its expensive forms one cycle ahead and register them. Check that nothing changes the source in the cycle between.
- When adding many values, keep the running sum in carry-save form and add once at the end.
- Before driving many pins of a memory macro from one gate, look up the pin capacitance in the library. Macro pins can load a driver far more than gate inputs do.

## Verification

- After every edit, run the compile or lint step before starting a long synthesis run. It finds a reference to a removed signal in seconds.
- Test arithmetic at its extreme inputs before random ones: every input at its most negative, every input at its most positive, and zero. Random vectors rarely put every input at its extreme at once, which is where a stage that is one bit too narrow overflows.
- Run each change with more than one data seed and more than one power-up seed (random starting values in the flops).
- Work out the width of each sum from the largest value it can hold, and put that working in a one-line comment.
