# Vs
V/S vegetables and fruits give you fresh and organic products at your doorstep 
# In a Django app, e.g., 'produce_api/models.py'
from django.db import models
from django.contrib.auth.models import User

# Extend the default User model for B2B/B2C roles (a simplified approach)
class UserProfile(models.Model):
    USER_TYPE_CHOICES = (
        ('B2C', 'Consumer'),
        ('B2B', 'Business Customer'),
        ('Vendor', 'Vendor/Farmer'),
        ('Driver', 'Delivery Driver'),
    )
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    user_type = models.CharField(max_length=10, choices=USER_TYPE_CHOICES, default='B2C')
    business_name = models.CharField(max_length=255, blank=True, null=True)
    # Add fields for HSN codes, GST info etc., relevant for B2B invoicing

class Category(models.Model):
    name = models.CharField(max_length=100)
    # ... other fields

class Product(models.Model):
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    name = models.CharField(max_length=255)
    description = models.TextField()
    b2c_price = models.DecimalField(max_digits=10, decimal_places=2)
    b2b_price = models.DecimalField(max_digits=10, decimal_places=2) # Separate B2B pricing
    stock_level = models.PositiveIntegerField()
    image_url = models.URLField()
    vendor = models.ForeignKey(UserProfile, on_delete=models.CASCADE, related_name='products')

class Order(models.Model):
    ORDER_STATUS_CHOICES = (
        ('Pending', 'Pending'),
        ('Dispatched', 'Dispatched'),
        ('Delivered', 'Delivered'),
    )
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    status = models.CharField(max_length=20, choices=ORDER_STATUS_CHOICES, default='Pending')
    total_amount = models.DecimalField(max_digits=10, decimal_places=2)
    created_at = models.DateTimeField(auto_now_add=True)
    # ... delivery details link, payment status, etc.

class OrderItem(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name='items')
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField()
    price_at_purchase = models.DecimalField(max_digits=10, decimal_places=2)
<img width="1748" height="1240" alt="1000014903" src="https://github.com/user-attachments/assets/e65076a5-a78e-4e2b-9c46-2a00c041b946" />
