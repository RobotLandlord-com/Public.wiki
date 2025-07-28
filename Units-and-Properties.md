## 🧭 Defining a "Property" in Robot Landlord

Robot Landlord is designed to support a wide range of real estate businesses—residential, commercial, storage, marina, campground, and more. At the heart of the system are two key concepts:

- **Properties**: Logical groupings of rentable spaces
- **Units**: The individual rentable entities (e.g., apartments, storage units, slips, sites)

But what exactly qualifies as a *property*? That question becomes especially important when dealing with complex layouts like storage facilities.

---

## 🧱 The Storage Facility Dilemma

Imagine a company owns two storage locations in town:

- **Eastside Rentals**: A fenced-in complex with 6 buildings, each containing 10 units
- **Westside Rentals**: A similar setup on the other side of town

Each **storage unit** is clearly a unit. But what about the **property**?

Should:
- The entire Eastside complex be treated as one property?
- Or should each building within Eastside be its own property?

There’s no single right answer—just different approaches depending on your goals.

---

## 🧩 Modeling Options

### **Option 1: One Property per Location**
- **Eastside Rentals** is a single property with 60 units
- **Westside Rentals** is another property with its own units

**Pros**:
- Simple to manage
- Works well if ownership and expenses are tracked at the location level

**Cons**:
- No visibility into individual buildings for maintenance or financial tracking

---

### **Option 2: One Property per Building**
- Each of the 6 buildings at Eastside is its own property
- Same for Westside

**Pros**:
- Enables detailed tracking of expenses, maintenance, and ownership per building

**Cons**:
- More complex to manage
- May feel excessive if buildings are functionally identical

---

## 🧾 Why It Matters

Choosing how to define a property isn’t just a technical decision—it directly impacts how you manage, report, and grow your business. The right level of granularity depends on your operational and financial needs.

This flexibility becomes especially important when:

- **Ownership varies by location**: For example, Eastside Rentals and Westside Rentals might be owned by the same investor group, but reported separately.
- **Ownership varies by building within a location**: One investor might own Buildings 1–3 at Eastside, while another owns Buildings 4–6. Treating each building as a separate property allows for accurate ownership tracking and revenue allocation.
- **Expenses need to be tracked at a detailed level**: Maintenance, insurance, or utility costs might be tied to specific buildings or structures.
- **Reporting needs to roll up by investor, location, or building**: Portfolios and holdings can be used to group properties in ways that reflect real-world ownership and management structures.
- **Other property types follow similar patterns**: Marinas (docks), parking garages (floors), and campgrounds (sections) often have the same layered complexity.

---

## 🧠 The Takeaway

Robot Landlord gives you the freedom to define properties in a way that matches your business needs. Whether you want to treat each building as a standalone property or group them under a shared location like Eastside Rentals, the system can support it. The key is choosing the level of detail that aligns with your operational and reporting goals.
