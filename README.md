**Overview**

A blogging API where users can create posts and comments. Uses Django REST Framework and JWT authentication.

**Features**

-JWT-based authentication

-CRUD operations for blog posts and comments

-Relational database with Django ORM

-REST API endpoints with DRF viewsets

**Tech Stack**

-Python, Django

-Django REST Framework

-SQLite

**Installation**

git clone <repo-url>
cd blog-backend
pip install -r requirements.txt
python src/manage.py migrate
python src/manage.py runserver

<details>
  <summary>API Endpoints</summary>

| Method | Endpoint              | Description              | Auth Required |
|--------|-----------------------|--------------------------|---------------|
| GET    | `/api/posts/`         | List all posts           | No            |
| POST   | `/api/posts/`         | Create a post            | Yes           |
| GET    | `/api/posts/<id>/`    | Retrieve a post          | No            |
| PUT    | `/api/posts/<id>/`    | Update a post            | Yes           |
| DELETE | `/api/posts/<id>/`    | Delete a post            | Yes           |
| GET    | `/api/comments/`      | List all comments        | No            |
| POST   | `/api/comments/`      | Create a comment         | Yes           |
| GET    | `/api/comments/<id>/` | Retrieve a comment       | No            |
| PUT    | `/api/comments/<id>/` | Update a comment         | Yes           |
| DELETE | `/api/comments/<id>/` | Delete a comment         | Yes           |

</details>
