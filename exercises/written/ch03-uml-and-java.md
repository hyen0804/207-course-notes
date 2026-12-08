# Chapter 3 — UML ↔ Java exercises

## Question 1 — from UML to Java

Reading the arrows in `images/uml-accounts.png`:

- `ChequingAccount` and `SavingsAccount` → `Account`: solid line, hollow triangle
  → **generalization** → `extends`.
- `SavingsAccount` → `InterestBearing`: dashed line, hollow triangle →
  **realization** → `implements`.
- `Account` and `withdraw` are in italics → `abstract`.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        // ...
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        // ...
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        // ...
    }

    @Override
    public void addInterest() {
        // ...
    }
}
```

Detail the diagram does not show: `Account` has no no-argument constructor, so
each subclass needs its own constructor that calls `super(balance)`.

## Question 2 — from Java to UML

Answer: [`plantuml/exercises/vehicles-uml-starter.puml`](../../plantuml/exercises/vehicles-uml-starter.puml)

- `Vehicle` is abstract (italic), and so is its `maxSpeed()` method.
- `make` is `protected`, shown as `#`; `batteryLevel` is `private`, shown as `-`.
- `Vehicle <|-- Car` and `Car <|-- ElectricCar`: two generalization arrows
  (solid line, hollow triangle).
- `Chargeable <|.. ElectricCar`: a realization arrow (dashed line, hollow
  triangle).
