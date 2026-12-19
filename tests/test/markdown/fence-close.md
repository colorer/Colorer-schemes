# Longer closing fence

~~~python
def inside():
    return 1
~~~~

# After longer tilde

```python
x = 1
````

# After longer backtick

````
aaa
```
``````

# After four-backtick opener

~~~~python
still = 1
~~~
closed = 2
~~~~

# After shorter inner run

~~~python
kept = 1
```
still python
~~~

# After mixed markers

~~~unknown
plain
~~~~

# After generic longer close

- item
    ~~~python
    def listed():
        return 1
    ~~~~
- after list fence
