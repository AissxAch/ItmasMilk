# ITMAS Milk 🥛✨
### Intelligent Milk Production Monitoring & Analytics System
*Système Intelligent de Suivi et d'Analyse de la Production Laitière*

---

[![Laravel Version](https://img.shields.io/badge/Laravel-v13.0-FF2D20?style=for-the-badge&logo=laravel)](https://laravel.com)
[![Python Version](https://img.shields.io/badge/Python-v3.10+-3776AB?style=for-the-badge&logo=python)](https://www.python.org)
[![MySQL](https://img.shields.io/badge/MySQL-v8.0-4479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

ITMAS Milk is a state-of-the-art **Decision Support System (DSS)** designed for precision dairy farming. Developed in collaboration with the **Institut de Technologie Moyen Agricole Spécialisé (ITMAS) - Guelma**, this platform integrates a dynamic MVC web architecture with an AI-driven predictive model. It helps dairy farmers, zootechnicians, and veterinarians monitor herd health, simulate lactation yields, and automatically calculate milk safety windows after veterinary treatments.

> [!NOTE]
> This repository is dedicated to the documentation, architectural patterns, and database design of the ITMAS Milk platform. It outlines the structural framework and AI formulas of the project without disclosing the proprietary source code files.

---

## 📌 Project Context

This pluridisciplinary project was developed under the supervision of **Dr. Ahcene BENABDALLAH** at the **University of 8 May 1945 Guelma** (Faculty of Mathematics, Computer Science, and Material Sciences) for the Academic Year **2025 - 2026**.

* **Presented by:**
  * ACHOURI Aissa
  * SABEGH Nour el Islam
  * REHAILIA Abderrahmen
* **Partner Institution:**
  * Institut de Technologie Moyen Agricole Spécialisé (ITMAS) - Guelma, Algeria.

---

## 🌟 Key Features

### 📊 1. Analytics & Dashboard
* Real-time tracking of critical herd metrics (total cattle, active/dry/sick cows).
* Interactive graphs representing daily milk production and bulk tank records.
* Early-warning system for drop-offs in production and health flags.

### 🐄 2. Individual Herd Management
* Complete profile for every cow (unique ear tag number, breed: Holstein or Montbéliarde, body weight, parity, age in months, and Days in Milk).
* Automated calculation of lactation cycles and custom health status transitions.

### 💊 3. Veterinary Care & Withdrawal Compliance
* Structured catalog for veterinary medicines (Antibiotics, Anti-inflammatories, Antiparasitaires, Vaccines).
* **Automatic Milk Safe Date Calculation:** Prevents antibiotic contamination in the main bulk tank by dynamically forecasting the withdrawal period (Délai d'attente) based on administration date and medicine properties.

### 🔬 4. Machine Learning & Inferences
* Dynamic simulation of milk yield per cow according to climatic variables (temperature, relative humidity) and operational inputs (feed intake, milking frequency).
* Multi-model ensemble approach (Gradient Boosting & Random Forest) yielding a high-accuracy coefficient of determination $R^2 = 0.972$.

### 💾 5. System Administration & Backups
* One-click backup generation of the database schema and application configurations.
* Direct restore capability via compressed file uploads to prevent data loss on remote farm servers.

---

## 🛠️ Technology Stack

```mermaid
graph TD
    User([Farm Operator / Veterinarian]) -->|HTTPS / UI Interactivity| WebApp[Laravel Web App - MVC]
    WebApp -->|SQL Queries| DB[(MySQL 8.0 Database)]
    WebApp -->|REST POST JSON| MLService[Flask ML Microservice]
    MLService -->|Load Model| SerModel[Serialized ML Model]
    MLService -->|Return yield_kg JSON| WebApp
```

### Web Application Layer
* **Framework:** Laravel 13.0 (PHP 8.2+)
* **Database:** MySQL 8.0 (normalized relational schema with cascading constraints)
* **Frontend Reactivity:** Alpine.js, Livewire (Single-Page Application experience)
* **Styling:** Tailwind CSS (premium custom dark-mode theme)
* **Build Tool:** Vite

### Artificial Intelligence Layer
* **Micro-framework:** Flask (Python 3.10+)
* **Libraries:** Scikit-Learn, Pandas, NumPy
* **Core Algorithms:** Gradient Boosting Regressor, Random Forest Regressor

---

## 📐 Machine Learning & Feature Engineering

To achieve high predictive performance ($R^2 = 0.972$ and an MAE of $0.81$ kg/day), the Flask microservice performs real-time feature engineering before model inference:

### 1. Temperature-Humidity Index (THI)
Used to evaluate the combined impact of heat and moisture on the cows' metabolisms:
$$THI = T_c - (0.31 - 0.0031 \times RH) \times (T_c - 14.4) - 32$$
*Where:*
* $T_c$: Temperature in Celsius (°C)
* $RH$: Relative Humidity percentage ($0 \le RH \le 100$)

### 2. Heat Stress Index (HSI)
Triggered when the THI crosses the critical comfort threshold of 72:
$$HeatStress = \max(0, THI - 72)$$

### 3. Non-Linear Lactation Curve ($dim\_sq$)
Captures the biological rise and progressive decline of lactation over time:
$$dim\_sq = (DaysInMilk)^2$$

### 4. Metabolic Interaction Variable
Correlates body size with dry matter feed intake:
$$bw\_x\_feed = BodyWeight \times FeedIntake$$

---

## 🗄️ Relational Database Schema

Below are the key tables defining the core operations of the ITMAS Milk schema:

### Table: `cows`
Stores physical attributes and lactation parameters for each animal.

| Column Name | Data Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `bigint (PK)` | No | Auto-incremented primary key. |
| `tag_number` | `varchar(255)` | No | Unique visual identification ear tag. |
| `breed` | `enum('Holstein', 'Montbéliarde')` | No | Target breed. |
| `weight` | `decimal(6,2)` | No | Body weight in kilograms. |
| `parity` | `int` | Yes | Number of calving cycles. |
| `age_months` | `int` | No | Age of the cow in months. |
| `days_in_milk`| `int` | Yes | Current days of the active lactation cycle. |
| `status` | `enum('active', 'dry', 'sick', 'retired')` | No | Farm management status. |
| `last_milk_yield` | `decimal(6,2)` | Yes | Last predicted daily yield output (kg). |

### Table: `treatments`
Tracks clinical administrations and manages the safety period of milk harvesting.

| Column Name | Data Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `bigint (PK)` | No | Auto-incremented primary key. |
| `cow_id` | `bigint (FK)` | No | References `cows.id` (Cascades on delete). |
| `medicine_id`| `bigint (FK)` | No | References `medicines.id`. |
| `administered_by`| `bigint (FK)`| No | References `users.id` (Veterinarian). |
| `administered_at` | `datetime` | No | Timestamp of drug administration. |
| `dosage` | `varchar(255)` | Yes | Administered volume and method. |
| `milk_safe_at`| `datetime` | No | Dynamic safe date computed based on medicine withdrawal instructions. |

---

## 🌐 API Inter-service Specifications

The MVC app communicates with the Python ML microservice via synchronous REST API calls:

* **Endpoint:** `POST http://localhost:5000/predict`
* **Content-Type:** `application/json`

#### Sample JSON Payload
```json
{
  "breed": "Holstein",
  "parity": 2,
  "age_months": 36,
  "days_in_milk": 60,
  "body_weight_kg": 620,
  "temperature_c": 28.5,
  "humidity_pct": 65,
  "feed_intake_kg": 22,
  "bcs": 3.0,
  "milking_freq": 2
}
```

#### Successful JSON Response
```json
{
  "success": true,
  "milk_yield_kg": 31.47
}
```

---

## ⚡ Deployment & Installation Framework

### Prerequisites
* **PHP** 8.2 or 8.3
* **Composer** (PHP Package Manager)
* **NodeJS & NPM** (For frontend bundling)
* **Python** 3.10+ & `pip`
* **MySQL Server** 8.0+

### 1. Web Application Setup
1. Clone the project structure.
2. Install PHP and NPM dependencies:
   ```bash
   composer install
   npm install
   ```
3. Set up the environment variables:
   ```bash
   copy .env.example .env
   php artisan key:generate
   ```
4. Configure database settings in `.env` and run migrations:
   ```bash
   php artisan migrate --seed
   ```
5. Compile frontend assets:
   ```bash
   npm run build
   ```

### 2. Python ML Microservice Setup
1. Navigate to the model directory:
   ```bash
   cd ItmasModel
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate # On Windows: venv\Scripts\activate
   ```
3. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the Flask Server:
   ```bash
   python app.py
   ```

---

## 📄 License
This architecture description is released under the **MIT License**. For more information, please see the [LICENSE](LICENSE) file (if present).
