## Custom plural name for model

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
```
