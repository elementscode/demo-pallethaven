![Inventory with purchase orders, built by Claude Code on Elements: the stock list with 40 products, low-stock and out-of-stock counts, stock value at cost, and Low and In stock status pills.](https://elements.dev/demos/01a0f3a8-b040-7715-93c5-0e3201d37782/poster?v=efd1183ca526)

# Inventory with purchase orders, built by Claude Code on Elements

> Pallethaven is a full-stack app built with Claude Code on Elements.

Stock levels with low-stock flags and movement history, purchase orders emailed to suppliers and received line by line, all live.

Use this demo as inspiration, or as the starting point for your own app. Your agent creates a new app with this one as the scaffold, and you prompt it to add whatever features you want. The [demo page](https://elements.dev/demos/01a0f3a8-b040-7715-93c5-0e3201d37782) has the prompt that built this app.

## Run it on your machine

Use a terminal or VS Code. Both end with your own copy of this app running.

### Terminal

Paste this into a terminal. It installs Elements, creates your copy of this app and starts it.

macOS and Linux:

```bash
curl -fsSL "https://elements.dev/install?create=pallethaven&scaffold=demo-pallethaven" | sh
```

Windows, in PowerShell:

```powershell
irm "https://elements.dev/install.ps1?create=pallethaven&scaffold=demo-pallethaven" | iex
```

If Elements is already installed:

```bash
elements create pallethaven -scaffold=elementscode/demo-pallethaven
cd pallethaven
elements start
```

### VS Code

**1. Install Elements.** In VS Code, choose Terminal › New Terminal from the menu, paste the command for your system and press Enter.

macOS and Linux:

```bash
curl -fsSL https://elements.dev/install | sh
```

Windows:

```powershell
irm https://elements.dev/install.ps1 | iex
```

**2. Create your copy of this app.** Still in VS Code, open the command palette (Shift+Command+P on a Mac, Ctrl+Shift+P on Windows and Linux), type `new app`, select **Elements: New App** and press Enter. Paste this into the name box and press Enter:

```text
pallethaven -scaffold=elementscode/demo-pallethaven
```

Your copy of this app opens in VS Code with a terminal and Claude Code on the left.

**3. Start your app.** Paste this into that VS Code terminal and press Enter:

```bash
elements start
```

Your app opens in VS Code's browser.

The [getting started guide](https://elements.dev/start) shows each step with screenshots. Need help? Write to hello@elements.dev.

## How it's built

Pallethaven needed stock counts that change as people work, a history behind every number, purchase orders sent to suppliers by email, receiving line by line and a morning list of what to reorder. Each of those is a part of Elements, so the agent spent its 19 minutes on the shop itself.

- **Live stock and orders.** Products, stock movements, purchase orders and their lines are LiveTables. When a delivery is received, the stock list, the product's history and the order's status update on every open screen.

- **A history behind every number.** Every change to a count goes through one function that adjusts the stock and records why: a count, damage, a sale or a receipt against a purchase order.

- **Purchase orders by email.** Sending an order marks it sent and queues a job in the same transaction, so the supplier's email goes out once the order is saved as sent. Staff then receive it line by line, and the order moves to partly or fully received.

- **A morning digest.** A one-line cron schedule runs a job at 7am that emails each manager the products at or under their reorder point.

- **Server calls as function calls.** Creating orders, adding lines, receiving stock and editing products call server functions straight from the page with `@rpc`.

- **Data and roles from SQL.** Migrations define the shop and seed two logins, three suppliers, forty products and four orders, one in each status. Sessions and roles let staff count and receive stock and give managers the orders and product edits.

## Why Elements

Elements is an integrated full-stack app framework and a project server. The project server checks the agent's work as it builds: it type-checks the server and browser code, analyzes the program, applies migrations and runs the tests, then reports the results to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
