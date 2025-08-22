# python_sri

python_sri is a Python module to generate [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) hashes on the fly. It supports Python 3.10+, including [free threading](https://py-free-threading.github.io/), and has **zero dependencies**

## Quickstart

Use the package manager [pip](https://pip.pypa.io/en/stable/) to install python_sri.

```bash
pip install python_sri
```

Then import, setup and hash!

```python
from python_sri import SRI

# Creating an instance, providing your site's domain name and some config
sri = SRI('https://example.com', static={'directory': 'static', 'url_path': '/static'})

@sri.html_uses_sri('/')
def index() -> str:
    return '''
		...
        <link rel="stylesheet" href="static/main.css" integrity></link>
		...
	'''
# -> ...
#    <link rel="stylesheet" href="static/main.css" integrity="sha384-HASH"></link>
#    ...

sri.hash_html('/', '<script src="/static/main.js" integrity></script>')
# -> <script src="/static/main.js" integrity="sha384-HASH"></script>
```

## Usage

- Using Flask? Flask specific documentation is [here](https://github.com/lvoz2/python_sri/wiki/Flask)
- Using Django? Django specific documentation is [here](https://github.com/lvoz2/python_sri/wiki/Django)
- Using FastAPI? FastAPI specific documentation is [here](https://github.com/lvoz2/python_sri/wiki/FastAPI)
- Not using any of the above frameworks? Generic documentation is [here](https://github.com/lvoz2/python_sri/wiki/Generic)

## License

[MIT](https://choosealicense.com/licenses/mit/)
