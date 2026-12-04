# MetroGo – Self-Service Ticket Machine 🚌🚆

A desktop kiosk application that lets passengers buy **bus and train tickets**, built in **Java Swing** using the **Model–View–Controller (MVC)** pattern.

> **Software Construction Lab – Lab 13 (Open-Ended Lab)**
> Bahria University, Islamabad · Department of Software Engineering · Fall 2026
> **Student:** Aiman Farooq (09-131242-015) · **Instructor:** Engr. Saad Mazhar

---

## ✨ Features

**Kiosk (Tasks 1 & 2)**
- Choose a **destination**, **ticket type** (Single, Return, Day Pass), **passenger category** (Adult, Child, Senior) and **quantity** (1–10)
- **Live fare** that updates as soon as any option changes
- Pay with **Rs 10, 20, 50, 100, 500** notes, then get the exact **change**
- **Cancel** refunds exactly the notes that were inserted
- A printed **receipt** with ticket ID, date/time, route, type, category, quantity, amount paid and change
- Clear error messages for every invalid action, and the user never sees a crash or stack trace
- A **status bar** that confirms every click

**Enhancements (Task 3)**
- 🔐 **Admin mode:** a password-protected panel showing total sales, tickets sold per route and paper left, with buttons to refill paper and top up the change float
- 💰 **Smart change:** a greedy algorithm that gives change in the fewest notes, limited to what the machine actually holds
- 💾 **Persistence:** every sale is saved to `metrogo_sales.csv` and loaded again on the next start
- ⌨️ **Accessibility extras:** keyboard shortcuts (Alt + underlined letter), tooltips, Ctrl+Shift+A for admin

---

## 🧱 Architecture (MVC)

```
 View (Swing)              Controller                    Model (no Swing)
 ───────────────           ─────────────────             ──────────────────────
 KioskView      ──event──▶ KioskController  ──calls──▶   TicketMachine
 AdminDialog               AdminController               FareCalculator, ChangeCalculator
      ▲                          │                       Route, Ticket, PurchaseResult
      └──── show result / error ─┘                       TicketType, PassengerCategory
                                 │                       custom exceptions
                                 └──saves──▶ SalesRepository (CSV)
```

- **Model:** all business rules. It has **no `javax.swing` imports**, so it is tested with plain JUnit.
- **View:** builds the screen and shows what it is told. It contains no fare or payment logic.
- **Controller:** reads input from the view, calls the model, catches exceptions and updates the view.

---

## 💵 Fare rules

`fare = base fare × ticket-type multiplier × category multiplier × quantity` (rounded with `BigDecimal`, HALF_UP)

| Ticket type | Multiplier | | Category | Multiplier |
|---|---|---|---|---|
| Single | 1.0 | | Adult | 1.0 |
| Return | 1.8 | | Child | 0.5 |
| Day Pass | 2.5 | | Senior | 0.6 |

Example: *Central Station – University* (base Rs 60), Return, Senior → 60 × 1.8 × 0.6 = 64.8 → **Rs 65**

---

## ⚠️ Custom exceptions

All extend the checked `TicketMachineException`:

| Exception | When |
|---|---|
| `InsufficientFundsException` | Money inserted is less than the fare |
| `InvalidSelectionException` | No route chosen, or quantity outside 1–10 |
| `InvalidPaymentException` | Note not accepted (e.g. Rs 30), negative amount, or balance over Rs 5,000 |
| `OutOfPaperException` | No paper, or not enough paper for the quantity |
| `ExactChangeUnavailableException` | The machine cannot make the exact change |

---

## 🚀 How to run

**Requirements:** JDK 17 or newer.

### Eclipse
1. **File → Import → General → Existing Projects into Workspace**, then select the `MetroGo` folder.
2. Run `src/main/java/com/metrogo/app/MetroGoApp.java` with **Run As → Java Application**.
3. Run the tests: right-click `src/test/java` and choose **Run As → JUnit Test**.

### Without an IDE
- **Windows:** double-click `run.bat`
- **macOS / Linux:** `./run.sh`

### Maven
```bash
mvn test                          # run the JUnit 5 tests
mvn package                       # build target/MetroGo-1.0.jar
java -jar target/MetroGo-1.0.jar
mvn javadoc:javadoc               # generate the HTML documentation
```

**Admin password:** `admin123` (menu **File → Admin Panel…** or **Ctrl+Shift+A**)

---

## ✅ Testing

**43 JUnit 5 tests, all passing**, covering the model and persistence classes:

| Test class | Covers |
|---|---|
| `FareCalculationTest` | Every ticket type × category, quantity, rounding, invalid quantities, no route |
| `TicketMachineTest` | Valid/invalid money, balance limit, insufficient funds, change, refunds, paper, unique IDs, admin password |
| `ChangeCalculatorTest` | Greedy breakdown, limited stock, zero and impossible change |
| `SalesRepositoryTest` | Save and load, damaged lines, ID numbering after reload |

Manual GUI test cases are listed in [`docs/TESTING.md`](docs/TESTING.md).
---

## 📁 Project structure

```
MetroGo/
├── src/main/java/com/metrogo/
│   ├── app/              MetroGoApp – entry point, wires model, view and controller
│   ├── controller/       KioskController, AdminController
│   ├── model/            TicketMachine, FareCalculator, ChangeCalculator, Route, Ticket,
│   │                     PurchaseResult, TicketType, PassengerCategory, ReceiptFormatter,
│   │                     Denominations, RouteCatalog
│   ├── model/exception/  TicketMachineException + 5 subclasses
│   ├── persistence/      SalesRepository (CSV)
│   └── view/             KioskView, AdminDialog, Theme, StatusType, widgets/
├── src/test/java/        JUnit 5 tests
├── docs/
│   ├── javadoc/          generated HTML documentation (open index.html)
│   ├── DESIGN.md         design decisions and reflection
│   ├── TESTING.md        JUnit list and manual test cases
│   ├── wireframe.png, class-diagram.png
│   └── screenshots/
├── pom.xml
└── run.bat / run.sh
```

---

## 🛠️ Tools used

Java 17 · Java Swing · JUnit 5 · Maven · Javadoc · Eclipse IDE · Figma (wireframe) · Lucidchart (class diagram) · GitHub

