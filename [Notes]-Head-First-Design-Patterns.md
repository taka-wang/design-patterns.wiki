# Principles

- Encapsulate what varies. [CH1]
- Program to interface, not implementation. [CH1]
- Favor composition over inheritance. [CH1]

***

# Patterns

- Strategy pattern [CH1]

***

## Chapter 1 Introduction to Design Patterns

- Duck problem (塑膠鴨不應該有 Fly 的行為，用來提示 inheritance 有很多缺點)
- **Principle**: [Encapsulate what varies] Identify the aspects of your application that vary and separate them from what stays the same.
- **Principle**: Program to an interface, not an implementation. I.e., program to supertype.

	```java
	// program to an implementation (bad)
	Dog d = new Dog();
	d.bark();

	// program to an interface/supertype (good)
	Animal animal = new Dog();
	animal.makeSound();

	// assign the concrete implementation object at runtime
	a = GetAnimal(); // we don't know what the actual animal subtype is, it knows how to respond to makeSound()
	a.makeSound();
	```

- delegate

	```java
	public class Duck {
	    QuackBehavior quackBehavior; // reference to something that implements the QuackBehavior interface.
	    // more
	    public void performQuack() {
	        quackBehavior.quack();
	    }
	}
	```

- 動態改變行為 => strategy pattern (The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.)

	```java
	public void setQuackBehavior(QuackBehavior qb) {
	    quackBehavior = qb;
	}
	```

- **Principle**: Favor composition over inheritance (Has-A can be better than Is-A)
- Design Pattern is a common language (用來溝通的)

***


