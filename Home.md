# About WordGames

## Quick overview

It shouldn't be so hard to make a word game or puzzle!

There are a lot of word games and puzzles that require payment for access to the tools for building them or provide free-ish, but limited or scammy, tools.

`WordGames` is meant to be a collection of free and open tools for building word games and puzzles that are simple to use and don't restrict functionality.

The projects inside `WordGames` are individual tools to make word games that can be used alone or reused for other projects.

## What's available?

Right now there is only a word search builder.

### WordSearch

`WordSearch` is a project with the code for constructing a word search grid from a list of words. This code can be used in another program.

There is also a command line project, `WordSearchCmd`, which handles taking in a word list file and outputs the results to the screen and an output file. It demonstrates how to use the `WordSearch` project

## What's under consideration?

### WordGames

I'd like to be able to build crossword puzzles, so that might be the next project.

In the future these tools should have an API and web interface so they can be made more accessible.

### WordSearch

There are a lot of edge conditions I'd like to better handle, like having an anti-word list which can be used to make sure a word _doesn't_ show up in the resulting grid.

I'd also like to be able to construct non-grid shapes as the result, which will be an interesting challenge.

It may also be nice to be able to output a graphic directly from the results, with a solver guide.

Maybe there's some benefit to having the solver information presentable in multiple different ways.
