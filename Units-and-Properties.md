# 🧭 Property Modeling in Robot Landlord

Robot Landlord supports various property types (residential, commercial, storage, marina, etc.), each with a consistent structure: **Properties** contain **Units**.

## 🧱 The Dilemma

A storage business owns two locations:

- **Eastside Rentals**: 6 buildings, 10 units each  
- **Westside Rentals**: Similar setup across town  
- Both are owned by the same investor group

Each **unit** is clearly rentable. But what defines a **property**?

## 🧩 Modeling Options

### Option 1: One Property per Location
- Eastside and Westside are each a single property with 60 units

**Pros**: Simple setup  
**Cons**: No per-building expense or ownership tracking

### Option 2: One Property per Building
- Each building is its own property

**Pros**: Enables detailed tracking and supports split ownership  
(e.g., Investor A owns Buildings 1–3, Investor B owns 4–6)  
**Cons**: More complex to manage

## 🧾 Why It Matters

- Ownership may vary by **location** or **building**
- Expenses may be tracked at the building level
- Reporting may roll up by investor, building, or location
- Other property types (marinas, parking garages, campgrounds) follow similar patterns
## 🧠 Summary

Robot Landlord is flexible. You choose whether a property represents a whole location or an individual building—based on how you want to manage ownership, expenses, and reporting.
