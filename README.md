# Guess the Word

![A round in progress: G, I and U are found, A was wrong](docs/cover.jpg)

A small word game for the browser. You get one hint and a few guesses to find the hidden word.

## How it works

1. The game picks one of 50 words and shows a hint, such as "code hosting platform".
2. You type letters. Correct ones appear in their boxes and wrong ones go to a list.
3. You have as many guesses as the word has letters, plus four.
4. **Reset Game** starts a new round.

## The thinking behind it

The page has to remember three things at the same time: which letters are found, which are wrong, and how many guesses are left. Every key press changes these and then updates the screen. Bigger web apps work in the same way.

## Play it

Download the repo and open `index.html` in a browser. Nothing to install.
