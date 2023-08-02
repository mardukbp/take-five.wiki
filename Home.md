# Django Cheatsheet

## Model plural name

```python
class Person(models.Model):
    ...

    class Meta:
        verbose_name_plural = "people"
```

## Abstract model

```python
class Person(models.Model):
    ...

    class Meta:
        abstract = True

class Woman(Person):
   ...
```

## Auto-generate app/admin.py

```bash
# requires django-extensions
python manage.py admin_generator app > app/admin.py
```

## Display HTML without escaping

```python
from django.utils.safestring import mark_safe

mark_safe('<b>Hello</b>')
```

## Get the Base URL of the Django project

```python
from django.urls import get_script_prefix

get_script_prefix()
```

## Set the label of the empty choice in a dropdown/combobox (--------)

```python
field = forms.ModelChoiceField(queryset=..., empty_label="Choose a value")
````

## Disable Add, Delete or Change actions for a specific model

```python
class MyModelAdmin(admin.ModelAdmin):
     def has_add_permission(self, request, obj=None):
        return False

     def has_delete_permission(self, request, obj=None):
        return False

     def has_change_permission(self, request, obj=None):
        return False
```

## Define the model through which two models are related

```python
class Person(models.Model):
    name = models.CharField(max_length=255)
    hobbies = models.ManyToManyField(Hobby, through='PersonHobby')

    def __str__(self):
        return self.name

class PersonHobby(models.Model):
    person = models.ForeignKey(Person, on_delete=models.CASCADE)
    hobby = models.ForeignKey(Hobby, on_delete=models.CASCADE)

    def __str__(self):
        return f'The {self.hobby} of {self.person}'
```