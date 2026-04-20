
# Django Pagination Example

This project demonstrates a simple implementation of pagination in Django using a `Post` model and SQLite database.

## Features

* Display list of posts with pagination
* Navigate using First, Previous, Next, and Last buttons
* Highlight current page number
* Simple UI using HTML and CSS

## Model

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()

    def __str__(self):
        return self.title
```

## Setup

1. Clone the repository

```bash
git clone <your-repo-link>
cd <project-folder>
```

2. Create virtual environment and activate it

```bash
python -m venv env
env\Scripts\activate
```

3. Install dependencies

```bash
pip install django
```

4. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

5. Create superuser (optional)

```bash
python manage.py createsuperuser
```

6. Run server

```bash
python manage.py runserver
```

## Usage

* Open browser and go to:

```
http://127.0.0.1:8000/
```

* Add sample data using:

```bash
python manage.py shell
```

```python
from yourapp.models import Post
Post.objects.create(title="Apple", content="120/kg")
```

* Pagination will automatically divide posts into pages.

## Pagination Logic

* Uses Django `Paginator`
* Displays limited posts per page
* Provides navigation links
* Highlights current page

## Technologies Used

* Django
* HTML
* CSS
* SQLite

## License

This project is for learning purposes.
