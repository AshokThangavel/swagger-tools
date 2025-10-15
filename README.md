# swagger-tools
This is a **Caché Server Pages (CSP)** based application that displays a list of web applications available within the selected namespace. Each entry includes dispatch information and a Swagger specification URL. Clicking on a specific application allows you to retrieve its <a href="https://swagger.io/specification/v2/" target="_blank">Swagger API</a> definition in **JSON** format.

## Features

- Displays all available APIs in a selected namespace (e.g., `%SYS`).
- Shows:
  - **Dispatch Class**
  - **Namespace**
  - **Resource**
  - **Swagger Spec Endpoint**
  - **Status (Enabled/Disabled)**
- Provides a way to retrieve **Swagger (OpenAPI)** JSON for each web API.

## Sample Applications (Namespace: `%SYS`)

| API Endpoint    | Dispatch Class     | Resource        | Swagger Spec URL                                             | Status   |
|-----------------|--------------------|------------------|----------------------------------------------------------------|----------|
| `/api/atelier`  | `%Api.Atelier`     | `%Development`   | `/api/mgmnt/v1/%25SYS/spec/api/atelier`                       | Enabled  |
| `/api/deepsee`  | `%Api.DeepSee`     | *N/A*            | `/api/mgmnt/v1/%25SYS/spec/api/deepsee`                       | Enabled  |
| `/api/docdb`    | `%Api.DocDB`       | *N/A*            | `/api/mgmnt/v1/%25SYS/spec/api/docdb`                         | Enabled  |
| `/api/iam`      | *Unknown*          | *N/A*            | *Not shown*                                                   | Disabled |

> 🔍 Use the **search bar** to filter APIs and select a namespace from the dropdown menu.

---

## ⚙️ Installation

You can install ZIRIS DevHub by cloning this repository or importing the classes into your IRIS namespace:
1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/ZIRIS-DevHub.git
2. **Navigate to the project directory**:

   ```bash
   cd ZIRIS-DevHub
   ```

3. **Run the docker compose file**:

   ```bash
   docker compose -f docker-compose.yml up -d --build
   ```
---

<img width="1303" height="772" alt="image" src="https://github.com/user-attachments/assets/7e5fbecc-dde2-4fac-b8a2-e5011582c172" />

<img width="1290" height="759" alt="image" src="https://github.com/user-attachments/assets/f9f62fa5-21bc-4ab9-bfb5-55b3ea54ced3" />
