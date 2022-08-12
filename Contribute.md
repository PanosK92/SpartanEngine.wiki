I more than happy for anyone to contribute. So feel free to choose anything you would like to add/fix, and do a pull request.
<br/><br/>Coding manifestos is not something I'm a fan of, so I won't be sharing a thousand rules, but I am a fan of simplicity and consistency.
Therefore, I only have a few things for you to keep in mind.

# Simplicity
- Try to follow the [KISS](https://en.wikipedia.org/wiki/KISS_principle) principle whenever possible.
- If **auto** is used, the type must be deducible deducible by eye. Long iterator types can always be replaced with auto.

# Flexibility
- Choose the right tool for the job. Abstain from dogmas like "Only use orthodox C++" or "Only use modern C++".
- You can use tabs or spaces. The project will automatically replace all tabs with 4 spaces, so a consistent look is always maintained.

# Readability
- Use comments, but if you can name your code good enough, so that it doesn't need to be commented, that's ideal.
- Variables should be named like_this instead of likeThis, it's closer to natural language and can be easier for our brains.
- When you are initialising a lot of variables, try to align them, in a symmetrical manner, like so:
<br/>m_matrix&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= Matrix::Identity;
<br/>m_matrix_local = Matrix::Identity;
<br/>m_parent&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= nullptr;