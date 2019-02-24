### У проекті я планую використовувати такі основні веб ресурси:
- [Math.ly](https://math.ly/) (генерація випадкового тестового завдання на вказану тему)
- [MathJax](https://www.mathjax.org/) для відображення математики на сайті
- [MathQuill](http://mathquill.com/) для вводу математики
____
MathQuill та MathJax будуть використовуватися бещпосереднто на сайті
____
### Приклад використання Math.ly API у Python3:###
```python
from pprint import pprint
import requests
raw_url = "https://math.ly/api/v1/"
subject = "algebra/"
problem_type = "linear-equations"
difficulty = "beginner"
url = raw_url + subject + problem_type + ".json?difficulty=" + difficulty
result = requests.get(url)
pprint(result.json())
```

