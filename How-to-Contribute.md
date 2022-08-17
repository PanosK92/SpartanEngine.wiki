I more than happy for anyone to contribute. 

You can work on anything you like, from hardcore graphics stuff to tweaking the color of a button the editor.
If you need ideas on what to do, have a look at the [issues](https://github.com/PanosK92/SpartanEngine/issues) section.
I regularly open issues myself, not only to keep track of them but also for people to tackle them.

# Coding conventions
Coding manifestos is not something I believe in. There is value to them, but they claim more focus than I would like, focus that is better invested on solving problems. The key lies in balance, we need enough rules to ensure a productive level of consistency, but not more than that.

<img width="512" src="https://kristentwardowski.files.wordpress.com/2016/10/giant_book_m_peterka.jpg">

<br/>Therefore, only try to keep the following guidelines in mind.

## Simplicity
- Try to follow the [KISS](https://en.wikipedia.org/wiki/KISS_principle) principle whenever possible.
- Avoid [defensive programming](https://en.wikipedia.org/wiki/Defensive_programming), use asserts everywhere, if one asserts pops up, please stop and try to fix it.
- If **auto** is used, the type must be deducible deducible by eye. Long iterator types can also be replaced with auto.

## Flexibility
- Choose the right tool for the job. Abstain from dogmas like "Only use orthodox C++" or "Only use modern C++".
- You can use tabs or spaces. The project will replace all tabs with 4 spaces, so a consistent look is maintained across IDEs.

## Readability
- Use comments, but if you can name your code good enough, so that it doesn't need to be commented, that's ideal.
- Variables should be named **like_this** instead of **likeThis**, it's closer to natural language and easier for our brains to read.
- When you are initialising a lot of variables, try to align them, in a symmetrical manner, like so:
<br/>m_matrix&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= Matrix::Identity;
<br/>m_matrix_local = Matrix::Identity;
<br/>m_parent&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= nullptr;
<br/>A Visual Studio extension that does this for you can be found [here](https://marketplace.visualstudio.com/items?itemName=cpmcgrath.Codealignment).