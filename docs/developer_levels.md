# Developer levels

## Newbie

Welcome to the team! Here is a more-or-less-chronological (i.e. if you
get stuck, start working on the next one) list of what to do:

- [Become a tresinformal team member](https://github.com/tresinformal/drakkar/issues/1)
- [Install Qt Creator and SFML](https://github.com/tresinformal/drakkar/issues/16)
- [Modify README.md on master branch](https://github.com/tresinformal/drakkar/issues/19)
- [Make a branch for yourself via the GitHub web interface](https://github.com/tresinformal/drakkar/issues/47)
- [Modify README.md on your local hard drive on your own branch](https://github.com/tresinformal/drakkar/issues/48)
- [Add your branch's badges to the README.md](https://github.com/tresinformal/drakkar/issues/87)

When you feel comfortable with the workflow, you become a junior developer!

## Junior

Junior developers are those that feel comfortable enough with the workflow
to write their own tests. Next to programming, juniors will
occasionally teach newbies.

You will be practicing:

- Team development workflow
- git and GitHub
- C++ and SFML entry level development

Start from an idea of a visible change in the game,
for example, 'The players should be able to do a little dance'.
Create an Issue for that and assign yourself to it.
Work from big to small, in [test-driven development](how_to_tdd.md) fashion.

For a big Issue:

- Postpone the hard work, create simpler and simpler tests,
  until a test can be fixed by a small Issue
- Do push the `#ifdef`-ed tests

For a small Issue:

- Write a test that breaks the build
- Make the test pass
- Push to GitHub

Golden rules:

- Whatever you work on, always be assigned to an Issue
- Whatever code you develop, always be working to fix a test,
  unless you work on graphics
- If all tests pass, we are -by definition- happy :)

## Medior

A medior developer:

- writes tests and creates Issues for juniors and themselves
- does code reviews
- works on more complex issues, such as improving the architecture of
  the code or improving the continuous integration tools (whatever those are :-))
- sees the bigger picture of the code and the team

You know what to do :-)
