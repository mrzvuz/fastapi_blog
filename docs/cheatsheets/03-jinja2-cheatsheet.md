# Jinja2 Cheat Sheet

> A practical reference for using **Jinja2 Templates** with FastAPI to build dynamic HTML pages.

---

# Table of Contents

1. What is Jinja2?
2. Installation
3. Project Structure
4. Setting Up Templates
5. Rendering Templates
6. Variables
7. Comments
8. If Statements
9. Comparison Operators
10. For Loops
11. Loop Variables
12. Filters
13. Template Inheritance
14. Blocks
15. Include
16. Macros
17. Static Files
18. URL Generation
19. Forms
20. Whitespace Control
21. Escaping
22. Best Practices
23. Common Errors
24. Useful Commands

---

# What is Jinja2?

Jinja2 is a **server-side template engine** for Python.

It allows you to combine:

- HTML
- Python data
- Logic (if, for, etc.)

to generate dynamic web pages.

Instead of returning JSON:

```python
return {"message": "Hello"}
```

you can render an HTML page:

```python
return templates.TemplateResponse(...)
```

---

# Installation

```bash
uv add jinja2
```

---

# Typical Project Structure

```
app/

├── main.py
├── routers/
├── templates/
│   ├── layout.html
│   ├── home.html
│   ├── about.html
│   └── login.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
```

---

# Configure Templates

```python
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")
```

---

# Render a Template

```python
from fastapi import Request


@app.get("/")
def home(request: Request):

    return templates.TemplateResponse(
        "home.html", {"request": request, "title": "Home", "posts": posts}
    )
```

---

# Why is `request` Required?

Every Jinja2 template rendered by FastAPI **must** receive the `request` object.

```python
{"request": request}
```

Without it, FastAPI cannot properly render templates that rely on request context, such as URL generation.

---

# Display Variables

```jinja
{{ title }}
```

Example:

```python
"title": "Home"
```

Output:

```html
Home
```

---

# Access Object Attributes

```jinja
{{ post.title }}
```

---

# Dictionary Access

```jinja
{{ user["username"] }}
```

or

```jinja
{{ user.username }}
```

---

# Comments

```jinja
{# This comment is not rendered #}
```

---

# If Statement

```jinja
{% if title %}
    {{ title }}
{% endif %}
```

---

# If / Else

```jinja
{% if user %}
    Welcome!
{% else %}
    Please login.
{% endif %}
```

---

# If / Elif / Else

```jinja
{% if age >= 18 %}
    Adult
{% elif age >= 13 %}
    Teenager
{% else %}
    Child
{% endif %}
```

---

# Comparison Operators

```
==

!=

>

<

>=

<=

and

or

not

in

is

is not
```

Example

```jinja
{% if user.is_admin %}
```

---

# For Loop

```jinja
{% for post in posts %}

    <h2>{{ post.title }}</h2>

{% endfor %}
```

---

# Loop Variables

```
loop.index

loop.index0

loop.first

loop.last

loop.length

loop.revindex
```

Example

```jinja
{{ loop.index }}
```

---

# Nested Loops

```jinja
{% for category in categories %}

    {% for post in category.posts %}

    {% endfor %}

{% endfor %}
```

---

# Filters

Syntax

```jinja
{{ variable | filter }}
```

Example

```jinja
{{ username | upper }}
```

---

# Common Filters

```
upper

lower

title

capitalize

length

join

replace

default

safe

round

sort

reverse

first

last
```

Example

```jinja
{{ name | title }}
```

Output

```
Adam Smith
```

---

# Default Value

```jinja
{{ username | default("Guest") }}
```

---

# Length

```jinja
{{ posts | length }}
```

---

# Join

```jinja
{{ hobbies | join(", ") }}
```

---

# Template Inheritance

layout.html

```jinja
<!DOCTYPE html>

<html>

<body>

{% block content %}
{% endblock %}

</body>

</html>
```

home.html

```jinja
{% extends "layout.html" %}

{% block content %}

<h1>Home</h1>

{% endblock %}
```

---

# Blocks

```jinja
{% block content %}

...

{% endblock %}
```

Multiple blocks

```
title

head

content

sidebar

footer

scripts
```

---

# Include

```jinja
{% include "navbar.html" %}
```

Useful for

- Navbar
- Footer
- Sidebar
- Flash messages

---

# Macros

```jinja
{% macro button(text) %}

<button>{{ text }}</button>

{% endmacro %}
```

Call

```jinja
{{ button("Save") }}
```

Macros are reusable template functions.

---

# Static Files

FastAPI

```python
app.mount("/static", StaticFiles(directory="static"), name="static")
```

HTML

```jinja
<link
rel="stylesheet"
href="{{ url_for('static', path='css/main.css') }}">
```

Image

```jinja
<img
src="{{ url_for('static', path='images/logo.png') }}">
```

---

# URL Generation

```jinja
{{ url_for("home") }}
```

If your route is

```python
@app.get("/", name="home")
```

---

# HTML Forms

```html
<form action="/login" method="POST">

<input
type="text"
name="username">

<input
type="password"
name="password">

<button>

Login

</button>

</form>
```

---

# Auto Escaping

Safe

```jinja
{{ content }}
```

Unsafe

```jinja
{{ content | safe }}
```

Only use `safe` for trusted HTML.

---

# Whitespace Control

Trim whitespace

```jinja
{%- if user -%}
```

End

```jinja
{%- endif -%}
```

---

# Common Errors

Forgot `extends`

```
{% extends "layout.html" %}
```

Wrong

```
{% extend "layout.html" %}
```

Missing `request`

```python
{"request": request}
```

Wrong template folder

```
templates/

NOT

template/
```

Forgot block

```jinja
{% block content %}
```

Forgot endblock

```jinja
{% endblock %}
```

---

# Common Delimiters

Variables

```jinja
{{ ... }}
```

Statements

```jinja
{% ... %}
```

Comments

```jinja
{# ... #}
```

---

# Typical FastAPI Flow

```
Browser

↓

FastAPI Route

↓

Database

↓

Python Objects

↓

Jinja2 Template

↓

Rendered HTML

↓

Browser
```

---

# Best Practices

- Keep business logic in Python, not templates.
- Keep templates simple.
- Use template inheritance.
- Create reusable components with `include`.
- Use macros for repeated HTML.
- Store CSS in `/static/css`.
- Store JavaScript in `/static/js`.
- Store images in `/static/images`.
- Keep templates inside the `templates/` directory.
- Pass only the data needed by the template.
- Always include the `request` object when rendering.

---

# Jinja2 vs JSON API

| HTML (Jinja2) | JSON API |
|--------------|----------|
| Server renders HTML | Client renders UI |
| Good for websites | Good for SPAs and mobile apps |
| SEO-friendly | API-first architecture |
| Browser receives HTML | Browser receives JSON |
| Uses templates | Uses serializers/models |

---

# Useful Packages

```bash
uv add jinja2

uv add python-multipart
```

---

# Official Documentation

Jinja2

https://jinja.palletsprojects.com/

FastAPI Templates

https://fastapi.tiangolo.com/advanced/templates/

---

# Remember

Jinja2 has three primary responsibilities:

1. Display data.
2. Control page layout.
3. Reuse HTML through template inheritance.

Keep business logic inside Python and presentation logic inside Jinja2 templates.