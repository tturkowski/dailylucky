# dailylucky

A fair wheel of names for picking who runs today's standup, in the spirit of wheelofnames.com, styled for developers.

## What it does

- **Fair pick:** the winner is drawn with `crypto.getRandomValues` and rejection sampling, so every name has exactly the same chance. The winner is chosen before the wheel starts; the spin is just for show.
- **Skip yesterday's winner:** an optional toggle takes the previous day's pick off the wheel (on Monday it skips Friday's).
- **History:** every pick is logged; single entries can be removed, and a re-roll discards the pick it replaces.
- **Fairness test:** draws 100,000 times and shows the distribution with a chi-square check.
- **Keyboard:** <kbd>Space</kbd> spins, <kbd>Enter</kbd>/<kbd>Esc</kbd> closes the result, <kbd>R</kbd> re-rolls.

## Usage

It's a single static `index.html` with no build step and no dependencies. Open it in a browser or host it anywhere, such as GitHub Pages.

Names and history are stored in your browser's `localStorage`, so each browser keeps its own list. Have one person host the spin, for example by sharing their screen.

## AI-generated

This project was generated with AI ([Claude Code](https://claude.com/claude-code)).
