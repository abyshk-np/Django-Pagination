# Django Pagination Project

A simple Django project demonstrating how to implement pagination using Django’s built-in `Paginator`.

---

##  Features

* Display posts with pagination
* 3 posts per page
* Next / Previous navigation
* Clean and minimal structure

---

##  How It Works

This project uses Django's `Paginator` to split database records into multiple pages.

Example:

* `/ ?page=1` → first 3 posts
* `/ ?page=2` → next 3 posts

---

##  Project Structure

```
project/
│── app/
│   ├── models.py
│   ├── views.py
│   ├── templates/
│   │   └── post_list.html
│── manage.py
│── requirements.txt
```

---

##  Setup Instructions

### 1. Clone repo

```
git clone https://github.com/abyshk-np/Django-Pagination.git
cd PAGI
```

### 2. Create virtual environment

```
python -m venv env
env\Scripts\activate
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

### 4. Run migrations

```
python manage.py migrate
```

### 5. Run server

```
python manage.py runserver
```

---

##  Usage

Open:

```
http://127.0.0.1:8000
```

---

##  Screenshots

![](https://github.com/abyshk-np/Django-Pagination/blob/main/PAGI/APP1/image/Screenshot%202026-04-20%20190806.png)

![](ttps://github.com/abyshk-np/Django-Pagination/blob/main/PAGI/APP1/image/Screenshot%202026-04-20%20190814.png)

![](https://github.com/abyshk-np/Django-Pagination/blob/main/PAGI/APP1/image/Screenshot%202026-04-20%20190820.png)

![](https://github.com/abyshk-np/Django-Pagination/blob/main/PAGI/APP1/image/Screenshot%202026-04-20%20190830.png)

---

##  Notes


* Uses Django Paginator
* Easily customizable page size in views

---


