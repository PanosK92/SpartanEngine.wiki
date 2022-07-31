I more than happy for anyone to contribute. So feel free to choose anything you would like to add/fix.
<br/>Coding manifestos is not something I'm a fan of, so I won't be sharing a thousand rules, but I am a fan of simplicity and consistency.

Therefore, I only have a few things for you to keep in mind:
- Try to follow the [KISS](https://en.wikipedia.org/wiki/KISS_principle) principle whenever possible.
- Choose the right tool for the job. Abstain from dogmas like "Only use orthodox C++" or "Only use modern C++".
- Use auto only where it's necessary, a good example is an iterator which might have a type that's not so readable.
- Comments are not bad, but if you can name your code better, maybe you could avoid some of them.
- Variables should be named like_this instead of likeThis.
- You can use tabs, the project has been configured to replace them with 4 spaces, this way a consistent look is always maintained.
- When you are initialising a lot of variables, try to align them, in a symmetrical manner, like so:
<br/>m_matrix&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= Matrix::Identity;
<br/>m_matrix_local = Matrix::Identity;
<br/>m_parent&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= nullptr;