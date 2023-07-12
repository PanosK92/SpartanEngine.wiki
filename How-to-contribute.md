I am happy for anyone to contribute. 
You can work on anything you like, from hardcore graphics stuff to tweaking the color of a button in the editor.

If you need ideas on what to do:
- Have a look at the [issues](https://github.com/PanosK92/SpartanEngine/issues) section. I regularly open issues myself, to keep track of them and also for people to tackle them.
- You can also [join our Discord server](https://discord.gg/TG5r2BS), a growing community of 250+ members, where you can ask for ideas on what to do.
- The read me page has a [roadmap section](https://github.com/PanosK92/SpartanEngine#roadmap), that's also a way to see what things you could help with.

Below you can find some general guidelines and coding style examples.

## General guidelines
- Try to follow the [KISS](https://en.wikipedia.org/wiki/KISS_principle) principle whenever possible.
- Avoid [defensive programming](https://en.wikipedia.org/wiki/Defensive_programming), instead use asserts everywhere (offensive), if an assert pops up, it should be fixed asap.
- If **auto** is used, the type must be deducible by eye. Long iterator types can also be replaced with auto.
- Choose the right tool for the job. Abstain from dogmas like "Only use orthodox C++" or "Only use modern C++".
- You can use tabs or spaces. The project will replace all tabs with 4 spaces, so a consistent look is maintained across IDEs.
- Use comments, but if you can name your code good enough, so that it doesn't need to be commented, that's ideal.
- If a class doesn't need to have multiple instances, make it static. Don't invite unnecessary complexity.

## Naming
Variables should be named using the snake_case naming convention.
```
bool name_like_this;
```
It's closer to natural language and easier for our brains to read.

## Alignment
When you are initialising a lot of variables, try to align them, in a symmetrical manner, like so:
```
m_matrix       = Matrix::Identity;
m_matrix_local = Matrix::Identity;
m_parent       = nullptr;
```
A Visual Studio extension that automatically aligns like this can be found [here](https://marketplace.visualstudio.com/items?itemName=cpmcgrath.Codealignment).

## If statements
If statements should always have brackets, the brackets should be on their own lines, like so:
```
if (condition)
{
    // code
}
```
The only exception is the early exit if statements, which can have no brackets, like so:
```
if (condition)
    return
```

## Const correctness
Try to use const for function parameters, if needed. But don't worry all that much about const correctness.

## Workflow
Fork, work and do a pull request.