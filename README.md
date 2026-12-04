<img width="1917" height="915" alt="Screenshot 2026-12-02 233539" src="https://github.com/user-attachments/assets/ef57edbf-3b3d-42fa-88af-b9ff4f2e8978" />

<img width="1917" height="917" alt="Screenshot 2026-12-04 143614" src="https://github.com/user-attachments/assets/c538f7b5-9fe2-47a9-acb3-0d38d8a3d150" />

<img width="1917" height="910" alt="Screenshot 2026-12-04 144403" src="https://github.com/user-attachments/assets/fbefc805-4547-42f7-95b9-e061a87e17b3" />


<img width="1917" height="920" alt="Screenshot 2026-12-04 144312" src="https://github.com/user-attachments/assets/ca5bb67b-7d97-47bf-87ee-42a8e638f7d7" />


<img width="1917" height="912" alt="Screenshot 2026-12-04 144335" src="https://github.com/user-attachments/assets/9dc303e6-8ecc-4bc7-892f-063cc8a5e72f" />




# Product Management System

REST API + dashboard built with **Java 17, Spring Boot 3, Spring Data JPA, MySQL, HTML5, Bootstrap 5 and Vanilla JavaScript (Fetch API)**.

| Layer | Package / folder | Purpose |
|---|---|---|
| Presentation | `controller/ProductController` | REST endpoints under `/api/v1/products` |
| Business logic | `service/ProductService`, `ProductServiceImpl` | Validation, low-stock logic, reports |
| Persistence | `repository/ProductRepository`, `entity/Product` | Spring Data JPA -> MySQL |
| DTO | `dto/ProductDTO` | JSON request/response + validation |
| Errors | `exception/*` | Readable JSON errors (400 / 404 / 500) |
| Frontend | `src/main/resources/static` | `index.html`, `css/style.css`, `js/app.js` (Bootstrap 5 is bundled locally, no internet needed) |

---

## 1. Prerequisites

- **Java 17** (JDK 17 or newer, e.g. Temurin 17). Check with `java -version`.
- **Eclipse IDE for Enterprise Java and Web Developers** (any recent version with Maven support, "m2e", which is built in).
- **MySQL Server 8.x** (running on port 3306).
- **MySQL Workbench** (optional but recommended).
- Internet access the first time, so Maven can download the dependencies.

---

## 2. Database setup

1. Open **MySQL Workbench** and connect to your local server.
2. Choose **File -> Open SQL Script...** and select `database/productdb.sql` from this project.
3. Click the **lightning bolt** (Execute) button to run the whole script.
   It creates database `productdb`, table `Products` and 7 sample rows (delete the INSERT lines if you want an empty table).
4. **Set your MySQL password** in `src/main/resources/application.properties`:

   ```properties
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD   <-- replace with YOUR real MySQL password
   ```

   If your MySQL user is not `root`, change the username too.

---

## 3. Eclipse setup

1. **Extract** the ZIP. You get a folder named `ProductManagementSystem`.
2. Open **Eclipse**.
3. **File -> Import... -> Maven -> Existing Maven Projects -> Next**.
4. Click **Browse...** and select the extracted `ProductManagementSystem` folder (the one that contains `pom.xml`). The `pom.xml` should appear ticked. Click **Finish**.
5. Wait for the bottom-right progress bar ("Building workspace", "Downloading...") to finish.
6. **Update Maven dependencies:** right-click the project -> **Maven -> Update Project...** -> tick **Force Update of Snapshots/Releases** -> **OK**.
7. Make sure Eclipse uses Java 17+: right-click project -> **Properties -> Java Build Path -> Libraries** and check the JRE is 17 or newer. (If not: *Window -> Preferences -> Java -> Installed JREs -> Add* your JDK 17.)
8. Open `src/main/java/com/example/productmanagement/ProductManagementApplication.java`, right-click -> **Run As -> Java Application**.
9. **Verify startup.** The Console should end with lines similar to:

   ```
   Tomcat started on port 8080 (http) with context path ''
   Started ProductManagementApplication in 4.5 seconds
   ```

   Alternative: right-click project -> **Run As -> Spring Boot App** (only if you have Spring Tools installed).

---

## 4. Using the application

| What | URL |
|---|---|
| Frontend dashboard | http://localhost:8080/ |
| API base URL | http://localhost:8080/api/v1/products |
## 🌐 Live Demo

**[Product Management System – Open Live Application](https://product-management-system-production-f257ee99.up.railway.app/)**

The application is deployed on Railway using Spring Boot and MySQL.

**Features:**
- Product management (Add, View, Update, Delete)
- Inventory dashboard
- Product search and filtering
- Stock management and reports
- REST API integration
### API endpoints

| Operation | Method | Endpoint | Body / params | Success status |
|---|---|---|---|---|
| Add product | POST | `/api/v1/products` | JSON `ProductDTO` | **201 Created** |
| Display all | GET | `/api/v1/products` | none | **200 OK** |
| Get by ID | GET | `/api/v1/products/{productId}` | path ID | **200 OK** |
| Update | PUT | `/api/v1/products/{productId}` | path ID + JSON | **200 OK** |
| Delete | DELETE | `/api/v1/products/{productId}` | path ID | **204 No Content** |
| Price report | GET | `/api/v1/products/reports/price?minPrice=100` | `minPrice` | **200 OK** |
| Category report | GET | `/api/v1/products/reports/category?category=Electronics` | `category` | **200 OK** |
| Top-stock report | GET | `/api/v1/products/reports/top-stock?limit=5` | `limit` (> 0) | **200 OK** |
| Low-stock report (extra) | GET | `/api/v1/products/reports/low-stock` | none | **200 OK** |

Error statuses: **400** (validation / bad JSON / bad parameter), **404** (product not found), **405** (wrong method), **500** (unexpected; generic message only).

JSON shape (field names are identical in the API and the frontend):

```json
{ "productId": 1, "productName": "Wireless Mouse", "category": "Electronics", "price": 799.00, "quantity": 45, "lowStock": false }
```

`productId` and `lowStock` are generated by the server, so you do not send them in POST/PUT.

Error shape:

```json
{ "timestamp": "...", "status": 400, "error": "Bad Request", "message": "Validation failed",
  "path": "/api/v1/products", "fieldErrors": { "price": "Price must be greater than 0.00" } }
```

### Testing everything in the browser (http://localhost:8080/)

| # | Scenario | How to test | Expected result |
|---|---|---|---|
| 1 | Add valid product | Fill the form (e.g. Keyboard / Electronics / 1500 / 20) -> **Add product** | Green success alert, row appears, summary cards update |
| 2 | Missing name | Leave Product Name empty -> Add | Red message under the field, nothing saved |
| 3 | Missing category | Leave Category empty -> Add | Red message under the field |
| 4 | Zero / negative price | Enter 0 or -5 | "Price must be greater than 0.00" |
| 5 | Negative quantity | Enter -1 | "Quantity must be a whole number, 0 or more" |
| 6 | Display all | Open the page | All products in the table |
| 7 | Get by ID | Click **Edit** on a row (loads via `GET /{id}`) | Form fills with that product |
| 8 | Nonexistent product | Open http://localhost:8080/api/v1/products/9999 | 404 JSON "Product not found with id 9999" |
| 9 | Update | Edit -> change values -> **Update product** | Success alert, row updated |
| 10 | Delete | **Delete** -> confirm in the dialog | Row removed, summary updated |
| 11 | Filter by min price | "Minimum price" box -> **Filter** (or Price report -> Run) | Only products with price >= value |
| 12 | Filter by category | "Category" box -> **Filter** (or Category report) | Only that category (not case sensitive) |
| 13 | Top-stock | Top-stock report, limit 5 -> **Run** | 5 products, highest quantity first |
| 14 | Low-stock warning | Any product with quantity < 5 | Red row + red "Low stock" badge; Low-Stock card counts it |
| 15 | Dashboard summary | Add/delete products | Total Products, Total Quantity, Low-Stock update |
| 16 | Frontend <-> backend | Stop the app and click Refresh | Red "Cannot reach the server" alert; start the app again and it recovers |

### Testing the API with curl / Postman

```bash
# Add (201)
curl -i -X POST http://localhost:8080/api/v1/products -H "Content-Type: application/json" \
  -d '{"productName":"Monitor","category":"Electronics","price":9999.00,"quantity":7}'
# Missing name (400)
curl -i -X POST http://localhost:8080/api/v1/products -H "Content-Type: application/json" \
  -d '{"productName":"","category":"Electronics","price":10,"quantity":1}'
# All / by ID / not found (404)
curl -i http://localhost:8080/api/v1/products
curl -i http://localhost:8080/api/v1/products/1
curl -i http://localhost:8080/api/v1/products/9999
# Update (200)
curl -i -X PUT http://localhost:8080/api/v1/products/1 -H "Content-Type: application/json" \
  -d '{"productName":"Wireless Mouse","category":"Electronics","price":850,"quantity":40}'
# Delete (204)
curl -i -X DELETE http://localhost:8080/api/v1/products/1
# Reports
curl "http://localhost:8080/api/v1/products/reports/price?minPrice=100"
curl "http://localhost:8080/api/v1/products/reports/category?category=Electronics"
curl "http://localhost:8080/api/v1/products/reports/top-stock?limit=5"
curl -i "http://localhost:8080/api/v1/products/reports/top-stock?limit=0"   # 400
```

---

## 5. Automated tests

Located in `src/test/java`. They do **not** need MySQL (they use mocks and an in-memory H2 database):

- `ProductControllerTest` : status codes, validation (name, category, price, quantity), 404, bad JSON, report parameters.
- `ProductServiceImplTest` : business rules, low-stock flag, not-found handling.
- `ProductRepositoryTest` : price filter, case-insensitive category, top-N by quantity, low stock.

Run in Eclipse: right-click the project -> **Run As -> JUnit Test** (or **Run As -> Maven test**).

---

## 6. Troubleshooting

| Problem | Cause and fix |
|---|---|
| **MySQL connection failure** (`Communications link failure`, `Connection refused`) | MySQL is not running. Start it (Windows: *Services -> MySQL80 -> Start*) and check it listens on port 3306. |
| **Access denied for user 'root'@'localhost'** | Wrong username/password in `application.properties`. Replace `YOUR_MYSQL_PASSWORD` with the password you use in Workbench. |
| **Unknown database 'productdb'** | You have not run `database/productdb.sql`. Run it in Workbench (section 2). |
| **Table 'productdb.Products' doesn't exist / wrong column** | Re-run the SQL script. Do not rename tables/columns. |
| **Maven dependency errors** (red X on project, `Missing artifact`) | Check internet, then right-click project -> *Maven -> Update Project* (Force Update). Delete the `.m2/repository` folder entry that failed if it persists. |
| **Port 8080 already in use** | Stop the other program, or add `server.port=8081` in `application.properties` and use http://localhost:8081/. |
| **Spring Boot startup failure** | Scroll to the *last* `Caused by:` in the console. It is almost always the database URL, username or password. |
| **"Product not found" (404)** | The ID does not exist (maybe deleted). Click **Refresh data** or use `GET /api/v1/products` to see valid IDs. |
| **Frontend not loading** (white page / 404) | Open http://localhost:8080/ (not `file:///...index.html`). The app must be running; check the Console for "Started ProductManagementApplication". |
| **Java version mismatch** (`release version 17 not supported`, `UnsupportedClassVersionError`) | Eclipse is using an older JRE. Install JDK 17+, add it under *Preferences -> Java -> Installed JREs*, and select it in *Project -> Properties -> Java Build Path*. Then *Maven -> Update Project*. |
| **Page shows old data / old JS** | Hard refresh with Ctrl+F5. |

---

## 7. Lab evaluation checklist

- [ ] MySQL running; `productdb.sql` executed; password updated in `application.properties`
- [ ] Project imported in Eclipse (*Existing Maven Projects*), no red errors
- [ ] `ProductManagementApplication` runs; console shows "Started ProductManagementApplication"
- [ ] http://localhost:8080/ shows the dashboard with the 3 summary cards
- [ ] Add product works (201); invalid inputs show errors (400)
- [ ] Edit and Update work (PUT); Delete shows confirmation and works (204)
- [ ] Get by ID works; nonexistent ID gives 404 JSON
- [ ] Price, Category, Top-stock reports work
- [ ] Low-stock (quantity < 5) rows show the red badge
- [ ] Data is still there after restarting the application (persisted in MySQL)
- [ ] You can explain the 3 layers: Controller -> Service -> Repository -> MySQL, plus DTO and exception handler


## 🌐 Live Demo

**[Product Management System – Open Live Application](https://product-management-system-production-f257ee99.up.railway.app/)**
