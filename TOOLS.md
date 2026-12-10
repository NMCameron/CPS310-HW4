# Developer Tool Exploration

## Tool 1: Black

### What problem does this tool solve?
Black helps maintain consistent formatting, and readability for a project, and essentially eliminates the need to correct formatting issues.

### How did I use it?
Simply installed using `python -m pip install black`.  
Afterwards you can run Black and check which files need formatting help with `python -m black --check .`  
Then check the difference using `python -m black --diff .`  
Finally we can apply these changes by using `python -m black .`

### What did it find, change, or automate?
It corrected inconsistent spacing, and indentations within the file.

### What did I change in response?
I simply accepted the changes and allowed Black to format the files after review.

### Before and After
before-black.txt will be uploaded to Blackboard, and after is just the project as it is now.

### Would I use this tool again?
Yes, although I don't see it as the most useful tool. I think it is good to ensure spacing is proper, as a final check, but I try to keep my format consistent as I go.

---

## Tool 2: pytest-cov

### What problem does this tool solve?
This tool tells you how much of your project is being executed by your test suite. It helps developers identify gaps in their tests and allows them to improve reliability by adding those tests.

### How did I use it?
First I installed pytest and pytest-cov `python -m pip install pytest pytest-cov`  
And generated an initial coverage report with `python -m pytest --cov=. --cov-report=term-missing`

### What did it find, change, or automate?
It automatically created a report telling me what files and lines were not being executed by my tests.

### What did I change in response?
I added a couple more tests to improve overall coverage.

### Before and After
Before and after screenshots will be uploaded to Blackboard  
but initial coverage was 35% and improved to 43% after adding more tests.

### Would I use this tool again?
Yes, as I found it very helpful for me to ensure my code was being tested properly and adequately.

---

## Overall Reflection
### Which of the two tools provided the most value to your project, and why?  
pytest-cov provides the most value as it ensures your entire project has good test coverage. Though I particularly appreciated Black as I hate working with messy projects/files.