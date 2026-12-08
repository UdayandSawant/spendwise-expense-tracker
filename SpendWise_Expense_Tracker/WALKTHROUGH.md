# SpendWise Walkthrough: understand the project in 30 minutes

## 1. What the project does
SpendWise is an expense tracker. You add expenses (title, amount, category, date, note), pick a month, and see:
total spent, number of transactions, top category, change vs last month, a category donut chart and a list of transactions
you can edit or delete. The backend is a Spring Boot REST API; the page (HTML, CSS, JavaScript) is served by the same app.

## 2. Run it (3 steps)
You need **JDK 17+** and **Maven** (`java -version` and `mvn -version` must work).
1. Open a terminal in this folder (the one with `pom.xml`).
2. Run: `mvn spring-boot:run`
3. Open **http://localhost:8080** in the browser. Stop the app with `Ctrl + C`.

Then run the tests once: `mvn test` (15 tests; all should pass).

## 3. Big picture
```
Browser: index.html + style.css + app.js
   |  fetch() sends / receives JSON
   v
ExpenseController   (HTTP: URLs, status codes)
   v
ExpenseService      (rules: trim text, find expense, monthly summary)
   v
ExpenseRepository   (database queries)
   v
H2 database file    (./data/spendwise)  <- can be switched to MySQL
```

## 4. File by file
| File | Its job | Remember |
|---|---|---|
| `SpendWiseApplication.java` | Starts Spring Boot | `main()` calls `SpringApplication.run` |
| `controller/ExpenseController.java` | 5 endpoints under `/api` | `@RestController`, `@Valid @RequestBody`, returns JSON |
| `service/ExpenseService.java` | Business logic: create, list, update, delete, `summary(month)` | Trims the title, parses "2026-11" into a month, builds the summary |
| `repository/ExpenseRepository.java` | Database access | Derived query by date range, plus two JPQL queries (`SUM`, `GROUP BY`) |
| `entity/Expense.java` | The table `expenses` | `@Entity`, `@Id`, amount is `BigDecimal` |
| `dto/ExpenseRequest.java` | Incoming JSON with validation rules | `@NotBlank`, `@DecimalMin("0.01")`, `@Pattern` for categories |
| `dto/ExpenseResponse.java`, `SummaryResponse.java`, `CategoryTotal.java` | Outgoing JSON shapes | Java `record` classes |
| `exception/GlobalExceptionHandler.java` | Turns errors into JSON | 404 not found, 400 bad input |
| `resources/application.properties` | Database and server settings | Reads `DB_URL`, `DB_USER`, `DB_PASSWORD` if set |
| `resources/static/index.html` | The page structure | Ids used by app.js |
| `resources/static/style.css` | Look and feel | CSS variables, light and dark theme, responsive grid |
| `resources/static/app.js` | All page behaviour | `loadAll()`, `renderSummary()`, `renderBreakdown()`, `renderList()`, `onSubmit()` |
| `test/.../ExpenseServiceTest.java` | 7 unit tests (Mockito) | Repository is faked; tests service logic |
| `test/.../ExpenseApiTest.java` | 8 API tests (MockMvc + in-memory H2) | Calls the real endpoints |

## 5. Follow one click: "Add expense"
**In the browser (`app.js`)**
1. `onSubmit()` checks title, amount and date are filled; builds a JSON object.
2. `api('/api/expenses', POST)` sends it with `fetch`.

**On the server (Java)**
3. `ExpenseController.create()` receives the JSON. `@Valid` runs the rules in `ExpenseRequest`; if a rule fails, the
   `GlobalExceptionHandler` returns HTTP **400** with a message and the service is never called.
4. `ExpenseService.create()` creates an `Expense`, `apply()` trims the title and copies the fields.
5. `expenseRepository.save()` inserts the row into the H2 database.
6. The controller returns the saved expense with HTTP **201 Created**.

**Back in the browser**
7. `onSubmit()` shows a toast, switches the month picker to the expense's month and resets the form.
8. `loadAll()` calls `GET /api/expenses?month=...` and `GET /api/summary?month=...`.
9. `renderSummary()`, `renderBreakdown()` and `renderList()` redraw the cards, donut chart and list.

## 6. How the monthly summary is calculated (`ExpenseService.summary`)
1. `parseMonth("2026-11")` turns text into a `YearMonth` (no value = current month; wrong text = `BadRequestException`, HTTP 400).
2. `totalsByCategory(start, end)` runs a JPQL `GROUP BY` query: one row per category with its `SUM(amount)`.
3. The rows are sorted from highest to lowest; adding them gives **totalSpent**; the first one is the **top category**.
4. `totalBetween(...)` sums the **previous month** (null becomes 0).
5. `countByExpenseDateBetween(...)` gives the transaction count.
6. In `app.js`, the "change vs last month" is `(total - previous) / previous x 100`. The donut uses a CSS `conic-gradient`.

## 7. Validation and error messages
- Rules live on `ExpenseRequest` (title required, amount at least 0.01, category must be one of
  Food, Travel, Shopping, Bills, Entertainment, Health, Other, date required).
- Errors come back as JSON such as `{ "status": 400, "message": "Please check the form", "details": { "amount": "..." } }`.
- `api()` in `app.js` reads `details` / `message` and shows it in the form.

## 8. The database
- Default: H2 **file** database in the `data/` folder, created on first run (no install).
- To look inside while the app runs: open **http://localhost:8080/h2-console**, JDBC URL `jdbc:h2:file:./data/spendwise`,
  user `sa`, empty password, then run `SELECT * FROM expenses;`.
- MySQL: set `DB_URL`, `DB_USER`, `DB_PASSWORD` environment variables (see README) and run again.

## 9. The tests
- `ExpenseServiceTest` (7): create trims the title; update/delete of a missing id fails; delete works; summary totals,
  top category and last month; empty month; invalid month text.
- `ExpenseApiTest` (8): create then list; other months are not listed; invalid amount gives 400; unknown category gives 400;
  summary adds up; update works; delete then second delete gives 404; bad month gives 400.
- Each API test uses its own month (2031-01, 2031-02, ...) so tests do not disturb each other.

## 10. Learn by changing things (try these)
1. **Add a category "Education":** add it to the `@Pattern` in `ExpenseRequest.java` **and** to `CATEGORIES` in `app.js`
   (icon and colour). Restart and add an expense.
2. **Change the port:** add `server.port=9090` in `application.properties`; open http://localhost:9090.
3. **Break a rule on purpose:** change `@DecimalMin("0.01")` to `"5"`, run `mvn test`, read which test fails and why. Undo it.
4. **See a 400 error:** in Postman or curl send a POST to `/api/expenses` with `"amount": -5`.
5. **Look at the data:** open the H2 console (section 8) and run the `GROUP BY` yourself:
   `SELECT category, SUM(amount) FROM expenses GROUP BY category;`

## 11. Honest limits (say these in an interview)
- No login: it is a single-user app. All categories are fixed in code. No pagination.
- Good next steps: Spring Security with JWT so each user sees only their own data, a categories table, pagination,
  Flyway migrations, Docker, deployment.

## 12. Explain it in one minute
"SpendWise is an expense tracker. The browser page, written in HTML, CSS and JavaScript, calls a Spring Boot REST API with fetch.
The controller receives the JSON and validates it, the service applies the rules, and the repository saves it with JPA in an H2 database
(switchable to MySQL). A JPQL GROUP BY query gives the total per category, and the page shows the monthly summary and a category chart.
I tested the service with Mockito and the API with MockMvc."

## 13. If something goes wrong
| Problem | Fix |
|---|---|
| `mvn` is not recognised | Install Maven and reopen the terminal, or open the project in IntelliJ / VS Code and run `SpendWiseApplication` |
| "release version 17 not supported" | Install JDK 17 or newer (`java -version` shows the version) |
| "Port 8080 was already in use" | Stop the other program or set `server.port=9090` |
| Blank page or no data | Open the browser console (F12) and the terminal and read the first error; check the URL is http://localhost:8080 |
| A test fails | Read the first failure message; it names the test and the expected vs actual value |
| Anything else | Copy the first error message and ask for help |
