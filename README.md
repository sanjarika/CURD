# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 12-10-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```

# PROGRAM: STUDENT MANAGEMENT CRUD APPLICATION

# models.py

from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name


# views.py

from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

def add(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']
        Student.objects.create(name=name, email=email)
        return redirect('home')
    return render(request, 'home.html')

def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
        return redirect('home')

    return render(request, 'update.html', {'student': student})

def delete(request, id):
    student = get_object_or_404(Student, id=id)
    student.delete()
    return redirect('home')


# app urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]


# project urls.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('crudapp.urls')),
]


# home.html

<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD Application</title>
</head>
<body>

<h1>Student Management System</h1>

<h2>Add Student</h2>

<form method="POST" action="{% url 'add' %}">
    {% csrf_token %}
    <input type="text" name="name" placeholder="Enter Name" required>
    <input type="email" name="email" placeholder="Enter Email" required>
    <button type="submit">Add Student</button>
</form>

<h2>Student Details</h2>

<table border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
        <th>Actions</th>
    </tr>

    {% for student in students %}
    <tr>
        <td>{{ student.id }}</td>
        <td>{{ student.name }}</td>
        <td>{{ student.email }}</td>
        <td>
            <a href="{% url 'update' student.id %}">Update</a>
            <a href="{% url 'delete' student.id %}">Delete</a>
        </td>
    </tr>
    {% endfor %}
</table>

</body>
</html>


# update.html

<!DOCTYPE html>
<html>
<head>
    <title>Update Student</title>
</head>
<body>

<h1>Update Student Details</h1>

<form method="POST">
    {% csrf_token %}

    <input type="text" name="name"
           value="{{ student.name }}" required>

    <input type="email" name="email"
           value="{{ student.email }}" required>

    <button type="submit">Update Student</button>
</form>

<a href="{% url 'home' %}">Back</a>

</body>
</html>

```


## OUTPUT
<img width="1915" height="963" alt="Screenshot 2026-12-06 221848" src="https://github.com/user-attachments/assets/0d08859d-29d0-4798-87ee-2934e4af8a8b" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


