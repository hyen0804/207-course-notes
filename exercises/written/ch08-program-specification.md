# Chapter 8 — Program Specification exercises

## Question 1 — Noun–verb analysis and a UML class diagram

> *A **library** lets **members** borrow **items**. Each item has a **title** and
> a unique **catalogue number**. **Books** can be borrowed for three weeks;
> **DVDs** can be borrowed for one week. Some items are **reference-only** and
> cannot be borrowed at all. Members log in with a **member number** and can
> place a **hold** on an item that is currently on **loan**. **Librarians** can add
> new items to the **catalogue** and can waive a member's **late fee**.*

### 1. Nouns → candidate classes

| Noun | Decision | Reason |
|------|----------|--------|
| library | rejected as a class | It is the whole system; its job of knowing every item goes to `Catalogue`. |
| member | **class** `Member` | Has state (member number, late fee) and behaviour (log in, place hold). |
| item | **class** `Item` (abstract) | Common supertype for everything in the catalogue. |
| title | attribute of `Item` | A simple value. |
| catalogue number | attribute of `Item` | A simple value that identifies an item (unique key). |
| book | **class** `BorrowableItem` with a 21-day loan period | Differs from a DVD only in loan period (see step 3). |
| DVD | **class** `BorrowableItem` with a 7-day loan period | Same reason as book. |
| three weeks / one week | attribute value (`loanPeriodDays`) | Data, not a type. |
| reference-only item | **class** `ReferenceItem` | Behaves differently: it cannot be borrowed. |
| member number | attribute of `Member` | A simple value used to log in. |
| hold | **class** `Hold` | Must be remembered, links a member to an item, has a date. |
| loan | **class** `Loan` | "Currently on loan" plus a due date (needed for late fees) is real state. |
| librarian | **class** `Librarian` | Has behaviour (add item, waive fee). |
| catalogue | **class** `Catalogue` | Holds and finds items by catalogue number. |
| late fee | attribute of `Member` | An amount owed. |

### 2. Verbs → responsibilities

| Verb phrase | Responsibility | Class |
|-------------|----------------|-------|
| borrow items | `borrow(member)` creates a `Loan` | `BorrowableItem` (via `Borrowable`) |
| can be borrowed for N weeks | know its own loan period | `BorrowableItem` |
| cannot be borrowed at all | does **not** offer `borrow` | `ReferenceItem` |
| log in with a member number | `logIn(password)` | `LibraryUser` (inherited by `Member`) |
| place a hold | `placeHold(member)` creates a `Hold` | `BorrowableItem` |
| is currently on loan | `isOnLoan()` | `BorrowableItem` (asks its `currentLoan`) |
| add new items to the catalogue | `addItem(catalogue, item)` → `Catalogue.add(item)` | `Librarian`, `Catalogue` |
| waive a late fee | `waiveLateFee(member)` → `Member.waiveLateFee()` | `Librarian`, `Member` |

### 3. Inheritance vs. interface

- **Books and DVDs:** they differ only in the *value* of the loan period, so
  making two subclasses would add types that add no behaviour. I use one
  `BorrowableItem` class with a `loanPeriodDays` field (21 for books, 7 for
  DVDs). If books and DVDs later gain different behaviour (for example, DVDs
  get a rental charge), they can become subclasses then.
- **Reference-only vs. borrowable:** borrowing is a *capability* that only some
  items have, so it goes in a `Borrowable` interface that only `BorrowableItem`
  realizes. `ReferenceItem` extends `Item` but has no `borrow()` method at
  all, so the compiler stops anyone borrowing it. The alternative, a `borrow()`
  that throws an exception, breaks LSP: not every `Item` could be used where an
  `Item` is expected.
- **Member and Librarian:** both are users who log in, so they share an
  abstract `LibraryUser` with `name` and `logIn`. The spec doesn't say whether
  a librarian can also borrow. If they can, `Librarian` could extend `Member`
  instead. This is an open question for the client.

### 4. UML class diagram

See [`plantuml/exercises/library-uml-starter.puml`](../../plantuml/exercises/library-uml-starter.puml).

## Question 2 — Scenario walk-through

> A member places a hold on an item that is currently on loan.

| # | Step | Responsible | Collaborators |
|---|------|-------------|---------------|
| 1 | The member logs in with their member number. | `Member` (`LibraryUser.logIn`) | — |
| 2 | The member looks up the item by catalogue number. | `Catalogue.find` | `Item` |
| 3 | The system checks that the item can be borrowed at all. | the item's type: only a `Borrowable` offers `placeHold` | `Borrowable` |
| 4 | The system checks the item is currently on loan. | `BorrowableItem.isOnLoan()` | `Loan` |
| 5 | A `Hold` is created, recording the member and the date. | `BorrowableItem.placeHold(member)` | `Hold`, `Member` |
| 6 | The hold is stored so it can be found when the item comes back. | `BorrowableItem` (its `holds` list) | `Hold` |
| 7 | When the item is returned, the first hold's member is next in line. | `BorrowableItem.returnItem()` | `Hold`, `Member` |

**Changes made while walking through:**

- Step 4 had no class that knew whether an item was on loan, so I added `Loan`
  and a `currentLoan` field on `BorrowableItem`.
- Step 6/7: the first draft stored holds only on `Member`. When the item came
  back there was no easy way to find who was waiting, so the item now keeps
  its own `holds` list.
- Step 2 needed a way to find an item by catalogue number, so I added
  `Catalogue.find`.

**Which class should know whether an item is currently on loan?**

1. **The item itself** (`BorrowableItem` holds a `currentLoan`). Easy to ask
   (`item.isOnLoan()`), and the information sits next to the data it describes.
   Downside: answering "what does this member have out?" means scanning every
   item, unless `Member` also keeps a list, which duplicates the information.
2. **A separate `LoanRegistry` / the `Catalogue`**, holding every active `Loan`.
   One place for all loan data, so questions across items ("all overdue loans",
   "this member's loans") are easy, and items stay simple. Downside: every
   on-loan check goes through the registry, and there is one more class to keep
   in sync.
3. **The `Member`** (a list of their loans). Good for "what do I have out?" and
   for late fees, but bad for "is *this item* out?", which is the question this
   scenario needs.

I chose option 1 because the scenario asks about one specific item. If
reporting across loans becomes important, I would move to option 2.

## Question 3 — From a user story to a use case

**Name:** Reserve a study room
**Primary actor:** Student

**Preconditions:**
- The student is signed in.
- The student has selected a room, a date, and a time slot.

**Trigger:** The student submits the reservation.

**Success outcome:** A reservation for that room and time exists in the system
under the student's name, no other reservation overlaps it, and the student
sees a confirmation.

**Main success scenario:**
1. The student submits a reservation for the selected room, date, and time.
2. The system checks that the room has no reservation overlapping that time.
3. The system records the reservation for the student.
4. The system shows a confirmation with the room, date, and time.

**Extensions:**

- **2a. The room is no longer available** (someone else booked it after the
  student selected it):
  1. The system does not create a reservation.
  2. The system tells the student the room is no longer available at that time.
  3. The student can choose a different room or time; the use case resumes at
     step 1.
  *System state:* unchanged.

- **3a. The student already has a reservation at an overlapping time:**
  1. The system does not create the new reservation.
  2. The system tells the student they already have a booking at that time.
  *What the user sees:* an error message naming the conflicting booking.
  *System state:* unchanged.

**Review checklist:**
- One user goal (reserve one room for one time): yes.
- Preconditions are facts (signed in, selection made), not setup steps: yes.
- Each step is an actor action or an observable system responsibility: yes.
- Failure paths are kept in the extensions, not in the main flow: yes.
- Testable outcome (the reservation exists, doesn't overlap, confirmation is shown): yes.
- No UI widgets, classes, or database details: yes.
