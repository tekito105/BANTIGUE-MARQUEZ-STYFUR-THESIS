# STYFUR

**Web-Based Modular Furniture E-Commerce System with 2D Space Calculator and Photo-Overlay Visualizer for Stylish Furnish**

**Authors:** Marienelle B. Bantigue & Sean Nicoleson C. Marquez  
**Course, Year & Section:** Bachelor of Science in Computer Science — BSCS 3A

STYFUR is a lightweight, web-based modular furniture e-commerce platform developed in collaboration with **Stylish Furnish** (Showroom: Isarog, Quezon City; Registered: Marilao, Bulacan). The system is designed to help online furniture buyers reduce spatial and aesthetic uncertainty before placing an order, without relying on costly 3D modeling or augmented reality (AR) hardware.

---

## Repository Contents

* **Thesis Manuscript (`.docx`):** Chapters 1 and 2 (The Problem and Review of Related Literature; Methods), References, and Appendices.
* **Business Requirements Document:** Functional specifications, user workflows, and system rules for the customer storefront, visualization tools, and administrative dashboard.

---

## Key Features

1. **Core E-Commerce Storefront**
   * Product catalog browsing, category filtering, user account management, shopping cart, and order placement.
   * Orders default to **Pending** until the buyer submits proof of payment via Stylish Furnish's Facebook page and an administrator manually confirms payment to move the order to **To Ship**.

2. **Space Calculator & 2D Floor Plan Visualizer**
   * Uses a **2D Axis-Aligned Bounding Box (AABB)** collision and layout algorithm on a to-scale top-down room grid.
   * Allows buyers to input room dimensions (width and length) or select preset room sizes, drag furniture pieces, rotate items in 90-degree increments, and check fit status alongside remaining free space.

3. **Room Photo Overlay Visualizer** *(Separate from the Space Calculator)*
   * Allows buyers to upload a room photo or select a sample room and overlay transparent furniture PNGs (with selected angles and color variants).
   * Includes manual drag and resize controls to evaluate color, material, and theme compatibility.

4. **Product Customizer & Set Builder**
   * Enables fabric, color, and finish swatch swaps on selected customizable furniture items.
   * Allows customers to assemble residential or office furniture sets within defined minimum and maximum item limits and order them together.

5. **Administrative Module**
   * **Catalog & Dimension Management:** Add and update product details, pricing, images, and physical dimensions (width, depth, and height).
   * **Inventory Management:** Manual stock updates with automatic stock deduction once an order's payment is confirmed and moved to **To Ship**.
   * **Sales & Order Dashboard:** Track sales, verify payments manually, and update order statuses.

---

## Planned Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** PHP
* **Database:** MariaDB
* **Local Hosting & Testing:** XAMPP, Google Chrome, Visual Studio Code

---

## Development & Evaluation Methodology

* **Methodology:** Developmental Research following the **Agile** software development lifecycle.
* **Testing & Evaluation (ISO/IEC 25022:2016):**
  * **Technical Testing (5 IT Experts):** Unit Testing (completeness, format, range, consistency, database, and functionality checks) and System Testing.
  * **End-User Evaluation (30 Respondents — 2 Stylish Furnish Admins & 28 Prospective Buyers):** User Acceptance Testing (UAT) and the 16-item, 7-point **Computer System Usability Questionnaire (CSUQ)** evaluated against a 78% passing threshold and the Sauro–Lewis curved grading scale.

---

## Authors

* **Marienelle B. Bantigue**
* **Sean Nicoleson C. Marquez**

*Bachelor of Science in Computer Science (BSCS 3A)*  
*College of Arts, Sciences and Technology — De La Salle Araneta University*
