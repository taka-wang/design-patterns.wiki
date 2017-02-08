# Principles

- Tell, Don't Ask (Feature Envy)
- DRY (Don’t repeat yourself)
- Least Knowledge
- Programming to interfaces
- Encapsulate what varies.
- Program to interface, not implementation.
- Favor composition over inheritance.
- [OCP] Open for extension, but closed for modification.

## References

- [Why extends is evil](http://www.javaworld.com/article/2073649/core-java/why-extends-is-evil.html) - Allen Holub explained why extends in OOP is evil
- [Why getter and setter methods are evil](http://www.javaworld.com/article/2073723/core-java/why-getter-and-setter-methods-are-evil.html)
- [I give the orders around here!](https://crustyoldev.wordpress.com/2012/05/06/i-give-the-orders-around-here/) - explain Tell, Don't Ask principle
- [面向對象編程：這裡我說了算！](https://kb.cnblogs.com/page/144474/) - I give the orders around here in Chinese

## Notes

1. Rather than implement features you might need, you implement only the features you definitely need, but in a way that accommodates change.
1. For example, an object's instance variables (member fields that aren't constants), _**should always be private**_.
1. The only reasonable way to implement a useless method is to have it **throw an exception**, since it should never be called.
