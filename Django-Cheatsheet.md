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
