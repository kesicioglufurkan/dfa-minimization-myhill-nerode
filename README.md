# DFA Minimization

**Eleven states in, five states out, same language.**

A Python script that shrinks a deterministic finite automaton (DFA) to its minimal form with the Myhill-Nerode table-filling method. Plain Python, zero dependencies.

## How it works

1. Remove states that cannot be reached from the start state.
2. Mark every pair of accepting and non-accepting states as different.
3. Keep marking pairs whose transitions lead to an already marked pair.
4. Merge the pairs left unmarked, then remove dead states.

## Run

```bash
python main.py
```

Enter `0` when prompted. The script reads the automaton from `test1.txt`.

## Input format

```
0 1          alphabet
11           number of states
0            start state
3 4 8 9      accepting states
0 1 0        transition: from, to, symbol
...
```

Reachable states need single-character names.

## Example

The included 11-state automaton is reduced to 5 states:

```
Durumlar: 0 9 76 384 521
```

Here `384` is the merger of states 3, 8 and 4. The program's output is in Turkish.
