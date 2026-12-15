# Typinator

A small, no-install website for learning to touch type with all ten fingers, inspired by the
**Scheidegger method**: every finger has its own colour zone on the keyboard, and you learn the
keys a few at a time, starting from the home row.

## Features

- **15 levels**, each adding new keys: first the home row from the index fingers outwards
  (`fj`, `dk`, `sl`, `a;`, `gh`), then the keys above and below each finger
  (`ei`, `ru`, `ty`, `ow`, `nv`, `mc`, `bp`, `,.`, `qx`, `z`).
- **Patterns first, then words.** Each level starts with drills like `fff jjj fjfj`, weighted
  towards the new keys. Once enough letters are known, real words follow.
- **On-screen keyboard with colour zones.** Each finger has its own colour, and the next key to
  press is outlined.
- **Letters fade away.** Two levels after a letter is introduced, its label disappears from the
  keyboard (the colour stays). On the last level every label is hidden.
- **Hand placement guide**, opened automatically for new learners.
- **Results after each exercise:** keystrokes per minute, words per minute and accuracy. You need
  90% accuracy to move on.
- **Practise your mistakes.** Every wrong key is remembered as a letter pair (e.g. `de` when the
  `e` after `d` went wrong) together with the word. After each level a **bonus round** drills your
  hardest pairs, words containing them and the exact words you missed. Pairs you type correctly
  slowly drop out. Use **Practise my mistakes** to run a bonus round at any time. Your top trouble
  spots are shown after each exercise.
- **Progress is saved** in your browser (`localStorage`), so you can continue where you left off.
  You can jump back to any unlocked level or reset your progress.

## Usage

Play it online at **https://erikkallen.nl/typinator/**, or open `index.html` in a browser. That's it: there's no build step and nothing to install.

Keys:

- type the text shown; a wrong key turns red and you must type the right one before moving on
- `Esc` restarts the current exercise

## Customising

Everything is in `index.html`:

- `LEVELS`: the order in which keys are introduced
- `WORDS`: the word list (English by default)
- `PASS_ACCURACY`: accuracy needed to advance (default 90)
- `HIDE_AFTER`: how many levels before a learned letter's label is hidden (default 2)
- the `--pinky`, `--ring`, … CSS variables: the finger zone colours

## Limitations

Lowercase letters only; no capitals, numbers or symbols beyond `;`, `,` and `.`. QWERTY layout.
