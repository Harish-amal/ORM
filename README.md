# Ex02 Django ORM Web Application
## Date: 01-12-2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM

<img width="670" height="545" alt="image" src="https://github.com/user-attachments/assets/280303fa-3752-459d-86dd-24a643368e1e" />


## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
git clone <github-repository-url>
cd food_delivery
pip install django
django-admin startproject food_delivery
cd food_delivery
python manage.py startapp orders
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'orders',
]
from django.db import models

class Customer(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    phone = models.CharField(max_length=15)

    def __str__(self):
        return self.name


class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    address = models.TextField()

    def __str__(self):
        return self.name


class MenuItem(models.Model):
    restaurant = models.ForeignKey(
        Restaurant, on_delete=models.CASCADE
    )
    name = models.CharField(max_length=100)
    price = models.FloatField()

    def __str__(self):
        return self.name


class Order(models.Model):
    customer = models.ForeignKey(
        Customer, on_delete=models.CASCADE
    )
    order_date = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=50)

    def __str__(self):
        return f"Order {self.id}"


class OrderItem(models.Model):
    order = models.ForeignKey(
        Order, on_delete=models.CASCADE
    )
    food = models.ForeignKey(
        MenuItem, on_delete=models.CASCADE
    )
    quantity = models.IntegerField()

    def __str__(self):
        return self.food.name
from django.contrib import admin
from .models import Customer, Restaurant, MenuItem, Order, OrderItem

admin.site.register(Customer)
admin.site.register(Restaurant)
admin.site.register(MenuItem)
admin.site.register(Order)
admin.site.register(OrderItem)
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## OUTPUT

<img width="965" height="396" alt="image" src="https://github.com/user-attachments/assets/b0c6631c-e71e-458e-8494-f9c69c81b155" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
