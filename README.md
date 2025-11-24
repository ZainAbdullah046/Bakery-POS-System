# **LAYOUT TREE**

---

### **Top-Level Layout**
- **`Scaffold`**:
  - Contains the entire layout of the page.
  - The `body` is a **Column**.

---

### **Column (Main Layout)**
1. **Header Section**:
   - A **Container** with a height of `150` and a **Row** inside it.
   - The **Row** contains:
     - **Logo Section** (Flexible with `flex: 2`).
     - **Title Section** (Flexible with `flex: 4`).
     - **Clock and Date Section** (Flexible with `flex: 0`).
     - **Powered By Section** (Flexible with `flex: 0`).

2. **Divider**:
   - A horizontal divider between the header and the main content.

3. **Expanded Row (Main Content)**:
   - Contains the main content of the page.
   - The **Row** has three main sections:
     - **Navigation Column** (Left).
     - **Main Content Area** (Center).
     - **Receipt Section** (Right).

---

### **Detailed Layout Tree**

#### **1. Header Section**
- **Container** (Height: `150`, Background: `Color(0xFFD7BDA6)`):
  - **Row**:
    - **Flexible (flex: 2)**:
      - **Container**:
        - **Column**:
          - **ColorFiltered**:
            - **Image.asset** (Logo).
    - **Spacer** (3x for spacing).
    - **Flexible (flex: 4)**:
      - **Container**:
        - **Column**:
          - **Text** ("امتیاز بیکرز").
    - **Spacer** (3x for spacing).
    - **Flexible (flex: 0)**:
      - **Container**:
        - **VerticalDivider**.
    - **Flexible (flex: 0)**:
      - **Container**:
        - **Column**:
          - **RealtimeClock**.
          - **Text** (Day and Date).
    - **Flexible (flex: 0)**:
      - **Container**:
        - **Column**:
          - **Text** ("POWERED BY").
          - **Text** ("TRUST NEXUS").
          - **Row**:
            - **Tooltip** (Help Icon).
            - **Text** (Contact Number).
          - **Tooltip** (Admin Login Button).

---

#### **2. Divider**
- **Divider**:
  - Color: `Color(0xFFAB7843)`.
  - Thickness: `2`.

---

#### **3. Main Content Row**
- **Row**:
  - **Navigation Column**:
    - **Padding**:
      - **AnimatedContainer** (Width: `270`):
        - **Column**:
          - **Expanded**:
            - **Padding**:
              - **RawScrollbar**:
                - **SingleChildScrollView**:
                  - **Column**:
                    - **List.generate**:
                      - **SizedBox**:
                        - **_buildNavItem** (For each navigation item).

  - **Vertical Divider**:
    - Color: `Color(0xFFAB7843)`.

  - **Main Content Area**:
    - **Flexible (flex: 7)**:
      - **Container**:
        - **Column**:
          - **Row**:
            - **Text** ("مینو آئٹم منتخب کریں").
            - **Text** (Category Name).
          - **Divider**.
          - **Flexible**:
            - **GridView.builder**:
              - **ElevatedButton** (For each grid item):
                - **Container**:
                  - **Stack**:
                    - **ClipRRect** (Image).
                    - **Center**:
                      - **Container**:
                        - **Column**:
                          - **Text** (Item Name).
                          - **Text** (Price).

  - **Receipt Section**:
    - **Flexible (flex: 3)**:
      - **Container**:
        - **Column**:
          - **Container** (Receipt Header):
            - **Row**:
              - **Icon** (Receipt Icon).
              - **Text** ("Receipt").
          - **Expanded**:
            - **Column**:
              - **Icon** (Shopping Cart).
              - **Text** (No Items Message).
              - **Text** (Click to Add Items Message).
          - **Container** (Footer):
            - **Row** (Total):
              - **Text** ("TOTAL").
              - **Text** (Total Amount).
            - **Divider**.
            - **Row** (Buttons):
              - **ElevatedButton** ("Save Bill").
              - **ElevatedButton** ("Print Bill").

---

### **Summary of Layout**
1. **Header Section**:
   - A `Row` with logo, title, clock, and admin login button.

2. **Main Content Row**:
   - **Navigation Column**:
     - A scrollable column with navigation items.
   - **Main Content Area**:
     - A grid of menu items with images, names, and prices.
   - **Receipt Section**:
     - A receipt with a header, placeholder content, and footer.

---

# IMPORTANT LINE NUMBERS

Essential widgets in the interface.dart file, along with their **starting and ending line numbers**:

---

### **1. Scaffold**
- **Purpose**: The root widget of the page, containing the entire layout.
- **Starts at**: Line **61**
- **Ends at**: Line **396**

---

### **2. Header Section**
- **Purpose**: Displays the header with the logo, title, clock, and admin login button.
- **Starts at**: Line **63**
- **Ends at**: Line **211**

---

### **3. Divider**
- **Purpose**: A horizontal divider between the header and the main content.
- **Starts at**: Line **213**
- **Ends at**: Line **213**

---

### **4. Main Content Row**
- **Purpose**: Contains the navigation column, main content area, and receipt section.
- **Starts at**: Line **215**
- **Ends at**: Line **394**

---

#### **4.1 Navigation Column**
- **Purpose**: Displays the list of navigation items (categories).
- **Starts at**: Line **218**
- **Ends at**: Line **260**

---

#### **4.2 Main Content Area**
- **Purpose**: Displays the grid of menu items.
- **Starts at**: Line **266**
- **Ends at**: Line **357**

---

#### **4.3 Receipt Section**
- **Purpose**: Displays the receipt with a header, placeholder content, and footer.
- **Starts at**: Line **363**
- **Ends at**: Line **394**

---

### **5. `_buildNavItem` Method**
- **Purpose**: Builds individual navigation items for the navigation column.
- **Starts at**: Line **398**
- **Ends at**: Line **460**

---

### **Summary of Line Numbers**
| **Widget**               | **Start Line** | **End Line** |
|--------------------------|----------------|--------------|
| **Scaffold**             | 152             | 913          |
| **Header Section**       | 154             | 413          |
| **Divider**              | 213            | 213          |
| **Main Content Row**     | 215            | 394          |
| **Navigation Column**    | 422            | 469          |
| **Main Content Area**    | 482            | 643          |
| **Receipt Section**      | 644            | 908          |
| **`_buildNavItem` Method** | 916            | 1011          |

---