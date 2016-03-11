# Python PinguinoAPI

This is a simple API that allow to compile **Pinguino** source code without compilers locally installed.  
For practical uses we write a [Python module](https://pypi.python.org/pypi?%3Aaction=pkg_edit&name=pinguinoapi) that make more easy working with it.

The source code is available in [this repository](https://bitbucket.org/pinguinocloud/pinguino-api/src).

***

### Installation
The module is available in [PYPI](https://pypi.python.org/pypi?%3Aaction=pkg_edit&name=pinguinoapi)
```bash
pip install pinguino-api
```

### Register new user
```python
from pinguinoapi import PinguinoAPI
api = PinguinoAPI()
response = api.register(username="user", email="user@email.com", password="userpassword")
print(response)
```

### Generate Token
```python
from pinguinoapi import PinguinoAPI
api = PinguinoAPI()
response = api.get_token(username="user", password="userpassword")
print(response)
```

### Compile source code
Now you just need your personal **TOKEN** for compiling.
```python
from pinguinoapi import PinguinoAPI
api = PinguinoAPI(TOKEN)
code = "setup(){} loop(){}"
compile_ = api.compile(board="PINGUINO2550", code=code, compiler="sdcc")
print(compile_)
```