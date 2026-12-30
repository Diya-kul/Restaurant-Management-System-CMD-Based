# Restaurant-Management-System-CMD-Based

A command-line **Restaurant Management System** built with **TypeScript** and **Node.js**. It allows users to browse and search a food menu, manage a shopping cart, place or cancel orders, and generate itemized bills with GST calculation right from the terminal.

---

## Features

- **View Menu** — Display all available food items with their IDs and prices (in `₹`).
- **Search Food** — Find menu items by name/keyword.
- **Add Food to Cart** — Select items by ID with validation for availability and positive integer quantities.
- **View Cart** — Inspect items currently added to the cart.
- **Remove Food from Cart** — Remove specific items by food ID.
- **Place Order** — Review the cart, confirm the order (`yes/no`), calculate **5% GST**, clear the cart, and automatically generate the bill.
- **View Orders** — Display placed orders.
- **Cancel Order** — Cancel an existing order by Order ID.
- **Generate Bill** — Reprint the bill for any existing Order ID.

---

## Project Structure

```text
Restaurant-Management-System-CMD-Based/
├── dist/                  # Compiled JavaScript output
├── src/
│   ├── models/            # Data models
│   ├── services/          # Business logic
│   │   ├── MenuService.ts
│   │   ├── CartService.ts
│   │   └── OrderService.ts
│   ├── utils/             # Helper utilities
│   │   ├── input.ts       # CLI input handling (askQuestion, closeInput)
│   │   └── bill.ts        # Bill formatting & printing (generateBill)
│   └── index.ts           # Main entry point & menu loop
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
