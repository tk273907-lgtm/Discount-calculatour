# 🧠 Discount Engine (Strategy Pattern - Python)

A scalable and extensible discount calculation system built using the Strategy Design Pattern. This project demonstrates how to decouple pricing logic from business rules while dynamically selecting the best discount for a given product and user type.

---

## 🚀 Overview

In real-world systems (e-commerce, SaaS billing, etc.), pricing logic often becomes complex due to multiple overlapping discount rules. Hardcoding these rules leads to rigid and unmaintainable code.

This project solves that problem by:

* Encapsulating each discount logic into independent strategies
* Dynamically evaluating applicable discounts
* Selecting the most optimal price

---

## 🏗️ Architecture

The system follows the **Strategy Pattern**:

* `DiscountStrategy` → Abstract base class
* Concrete strategies:

  * `PercentageDiscount`
  * `FixedAmountDiscount`
  * `PremiumUserDiscount`
* `DiscountEngine` → Orchestrates and selects best discount

This design ensures:

* Open/Closed Principle (open for extension, closed for modification)
* Clean separation of concerns
* Easy scalability

---

## ⚙️ Features

* Plug-and-play discount strategies
* User-tier based pricing logic
* Safe price handling (no negative values)
* Easily extendable architecture
* Minimal coupling between components

---

## 📦 Example Usage

```python
product = Product('Wireless Mouse', 50.0)
user_tier = 'Premium'

strategies = [
    PercentageDiscount(10),
    FixedAmountDiscount(5),
    PremiumUserDiscount()
]

engine = DiscountEngine(strategies)
best_price = engine.calculate_best_price(product, user_tier)

print(best_price)
```

---

## 🧪 Example Output

```
Product: Wireless Mouse - $50
Best Price: $40.0 (Premium Discount Applied)
```

---

## 🧩 Adding New Discount

Create a new strategy by extending `DiscountStrategy`:

```python
class SeasonalDiscount(DiscountStrategy):
    def is_applicable(self, product, user_tier):
        return product.price > 100

    def apply_discount(self, product):
        return product.price * 0.85
```

No changes required in existing engine.

---

## ⚠️ Edge Cases Handled

* Prevents negative pricing
* Validates discount applicability before execution
* Ensures fallback to original price

---

## 📈 Future Improvements

* Logging applied discount strategy
* Support for stacking discounts (currently single best)
* Integration with database/API
* CLI or web interface
* Unit testing (pytest)

---

## 🧠 Concepts Demonstrated

* Strategy Design Pattern
* Abstraction & Polymorphism
* Clean Code Practices
* Separation of Concerns

---

## 📜 License

MIT License

