# Canteen Inventory System

A desktop canteen inventory management application built with Java Swing. The system provides a simple PIN-protected interface for tracking snack and beverage stock, recording stock movements, and reviewing inventory status at a glance.

## Overview

The Canteen Inventory System is a Java/Maven desktop app designed for managing canteen items in two categories: **Snacks** and **Beverages**. It includes a dashboard for stock visibility, item management screens, a stock in/out workflow, undo support, and a history log of stock transactions.

The project is organized with a clear separation between backend logic (inventory rules and data structures) and frontend UI (Swing panels and dialogs), making it easier to update the interface without changing the core inventory behavior.

## Features

- **PIN login** – protects access to the system (default PIN: `1234`).
- **Dashboard** – displays horizontal stock bars for Snacks and Beverages, with a visual low-stock indicator (items at 5 or below are highlighted in red).
- **Category management** – separate screens for Snacks and Beverages.
- **Item management** – add new items, delete existing items, and search items by name.
- **Stock In / Stock Out** – click an item card to open an action dialog and adjust quantity.
- **Capacity limit** – each item is limited to a maximum of 20 stocks.
- **Undo** – reverses the last add, delete, stock-in, or stock-out action.
- **History log** – records stock in/out actions with timestamps (newest first).
- **Sample data** – preloads 20 snack items and 20 beverage items on startup.
- **Logout confirmation** – confirms before returning to the login screen.

## Tech Stack

- **Language:** Java
- **UI:** Java Swing (AWT/Swing)
- **Build tool:** Maven
- **Packaging:** JAR
- **IDE support:** NetBeans (Maven project)

## Project Structure

```text
CanteenInventorySystem/
├── pom.xml
└── src/main/java/com/mycompany/canteeninventorysystem/
    ├── CanteenInventorySystem.java   # Main window and sidebar navigation
    ├── LoginForm.java                # PIN login screen
    ├── DashboardPanel.java           # Dashboard charts/stock overview
    ├── SnacksPanel.java              # Snacks screen (search/add/delete/undo/cards)
    ├── BeveragesPanel.java           # Beverages screen (search/add/delete/undo/cards)
    ├── HistoryPanel.java             # Stock history view
    ├── ItemActionDialog.java         # Stock In / Stock Out dialog
    ├── Refreshable.java              # Shared refresh interface for panels
    ├── InventoryManager.java         # Core inventory logic and data structures
    ├── InventorySeeder.java          # Initial sample data
    ├── Item.java                     # Item data model
    └── StockAction.java              # Undo action record
```

## Architecture

The codebase is split by responsibility:

### Backend (logic/data)
- `InventoryManager.java` – handles add, delete, search, stock updates, undo, and history.
- `Item.java` – represents an inventory item (name, category, quantity).
- `StockAction.java` – stores data needed to undo an action.
- `InventorySeeder.java` – loads initial sample items.

### Frontend (UI)
- `LoginForm.java` – PIN entry screen.
- `CanteenInventorySystem.java` – main frame, sidebar, and screen navigation.
- `DashboardPanel.java`, `SnacksPanel.java`, `BeveragesPanel.java`, `HistoryPanel.java` – application screens.
- `ItemActionDialog.java` – shared dialog for stock adjustments.
- `Refreshable.java` – interface used to refresh panels after data changes.

## Data Structures & Algorithms Used

The system uses core Java data structures and classic algorithms as part of its inventory logic:

- **`ArrayList<Item>`** – stores the inventory items.
- **Insertion Sort** – keeps items sorted alphabetically by name when an item is added.
- **Binary Search** – finds an item by exact name.
- **Linear Search** – used for category filtering and partial-name matching (e.g., searching "cok" to find "Coke").
- **`Stack<StockAction>`** – supports undo for the most recent action.
- **`LinkedList<String>`** – stores stock in/out history records.

## How to Run

### Prerequisites
- Java JDK installed (project is configured for Java 24 in `pom.xml`)
- Apache Maven
- NetBeans (recommended) or another Java IDE

### Run in NetBeans
1. Open NetBeans.
2. Go to **File > Open Project**.
3. Select the `CanteenInventorySystem` folder (the one containing `pom.xml`).
4. Click **Run Project** (or press `F6`).
5. Enter the PIN when prompted.

### Run with Maven (command line)
From the project directory (where `pom.xml` is located):

```bash
mvn clean compile exec:java
```

## Default Login

- **PIN:** `1234`

To change the PIN, update the `ACCESS_PIN` constant in:
`src/main/java/com/mycompany/canteeninventorysystem/LoginForm.java`

## Usage Notes

- Use the sidebar to switch between **Dashboard**, **Snacks**, **Beverages**, and **View History**.
- In Snacks/Beverages:
  - **Search Item** finds matching items (exact or partial name within the selected category view).
  - **Clear Search** resets the search filter.
  - **ADD** creates a new item in the current category.
  - **DELETE** removes an item by name from the current category.
  - **UNDO** reverses the last recorded action.
- Click an item card to open the **Stock In / Stock Out** dialog.
- Stock quantities must stay within `0` to `20`.

## Customization

- **Change default items:** edit `InventorySeeder.java`
- **Change stock limit:** update `MAX_CAPACITY` in `InventoryManager.java`
- **Change low-stock threshold (dashboard):** update `LOW_STOCK_LEVEL` in `DashboardPanel.java`
- **Change UI layout/styles:** edit the corresponding panel/form classes
- **Change inventory rules:** edit `InventoryManager.java`

## Known Limitations

- Data is stored in memory only (no database/file persistence). Closing the app resets inventory and history to the seeded sample data.
- Login uses a single hardcoded PIN.
- History records stock in/out actions (add/delete actions are undoable but not listed in the history panel).
- The project is configured for `maven.compiler.release` 24 in `pom.xml`; use a compatible JDK or adjust the setting for your environment.
