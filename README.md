# 🛒 Retail Sales Analytics & Inventory Intelligence Dashboard

[![SQL](https://img.shields.io/badge/SQL-PostgreSQL-blue)](https://www.postgresql.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-green)](https://www.python.org/)
[![Power BI](https://img.shields.io/badge/PowerBI-Desktop-yellow)](https://powerbi.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-red)](LICENSE)

> **End-to-end data analytics project** demonstrating production-grade data warehousing, ETL pipeline development, and business intelligence dashboard creation.

---

## 📋 **Table of Contents**
- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Solution Architecture](#️-solution-architecture)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation Guide](#-installation-guide)
- [Usage](#-usage)
- [Dashboard Preview](#-dashboard-preview)
- [Key Learnings](#-key-learnings)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 **Project Overview**

This project simulates a **real-world retail analytics platform** built for a Superstore company to:
- Track sales performance across products, customers, and regions
- Monitor inventory levels to prevent stockouts
- Calculate customer lifetime value for targeted marketing
- Analyze profitability by product category

**Project Stats:**
- **Database:** 120,000+ rows across 6 tables (star schema)
- **ETL Pipeline:** Python-based, processes 10K+ transactions
- **Dashboard:** 15+ DAX measures, 3 interactive pages
- **Time Reduction:** From 2-3 days manual reporting → <30 minutes

---

## 💼 **Business Problem**

**Stakeholder Pain Points:**
1. **Sales Team:** Spends 2-3 days monthly creating Excel reports
2. **Inventory Manager:** No real-time visibility into stock levels
3. **Finance:** Cannot quickly identify unprofitable products
4. **Marketing:** Lacks customer segmentation for campaigns

**Success Criteria:**
✅ Reduce reporting time by 70%+  
✅ Enable daily inventory insights  
✅ Identify top/bottom 20% of products instantly  
✅ Calculate customer lifetime value automatically

---

## 🏗️ **Solution Architecture**

```
┌─────────────────┐
│  Data Source    │
│  (Kaggle CSV)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Python ETL Pipeline                │
│  • Data Exploration                 │
│  • Cleaning & Transformation        │
│  • Synthetic Data Generation        │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  PostgreSQL Data Warehouse          │
│  • Star Schema Design               │
│  • 4 Dimension Tables               │
│  • 2 Fact Tables                    │
│  • Optimized Indexes                │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Power BI Dashboard                 │
│  • 15+ DAX Measures                 │
│  • Time Intelligence                │
│  • Interactive Visuals              │
└─────────────────────────────────────┘
```

---

## ✨ **Key Features**

### **1. Star Schema Data Warehouse**
- Optimized for analytical queries (OLAP)
- Dimension tables: Products, Customers, Stores, Dates
- Fact tables: Sales transactions, Inventory snapshots
- Foreign key relationships for data integrity

### **2. Production-Grade ETL Pipeline**
- **Extract:** Read from CSV using Pandas
- **Transform:** 
  - Data validation (null checks, type conversion)
  - Deduplication
  - Surrogate key generation
  - Calculated columns (profit, discount amounts)
- **Load:** Bulk insert into PostgreSQL

### **3. Advanced SQL Analytics**
- Window functions (RANK, LAG, LEAD)
- Common Table Expressions (CTEs)
- Rolling averages
- Year-over-year comparisons
- Cohort analysis

### **4. Interactive Power BI Dashboard**
- **Page 1 - Executive Overview:**
  - KPI cards (Revenue, Profit, Margin, Orders)
  - Monthly revenue trend chart
  - Category breakdown
  - Top 10 products
  
- **Page 2 - Sales Deep Dive:**
  - Product performance matrix
  - Regional analysis
  - Customer segmentation
  - Discount impact analysis
  
- **Page 3 - Inventory Intelligence:**
  - Stock level monitoring
  - Stockout alerts
  - Inventory turnover ratio
  - Reorder recommendations

### **5. Business Metrics**
| Metric | Description | Formula |
|--------|-------------|---------|
| **Total Revenue** | Sum of all sales | `SUM(sales_amount)` |
| **Profit Margin %** | Profitability ratio | `(Profit / Revenue) × 100` |
| **Customer LTV** | Lifetime value | `Revenue / Unique Customers` |
| **Revenue MoM %** | Month-over-month growth | `((Current - Previous) / Previous) × 100` |
| **Stockout Rate** | Inventory availability | `(Stockout Days / Total Days) × 100` |
| **Inventory Turnover** | Stock efficiency | `COGS / Avg Inventory` |

---

## 🛠️ **Tech Stack**

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Database** | PostgreSQL 15 | Data warehouse (OLAP) |
| **ETL** | Python 3.9+ (Pandas, NumPy) | Data processing |
| **Visualization** | Power BI Desktop | Interactive dashboards |
| **Version Control** | Git & GitHub | Code management |
| **Documentation** | Markdown | Technical docs |

**Why These Tools?**
- **PostgreSQL:** Free, supports advanced SQL, industry-standard
- **Python:** Flexibility, extensive libraries, automation
- **Power BI:** Rich visuals, DAX for calculations, enterprise adoption

---

## 📁 **Project Structure**

```
retail-analytics-project/
│
├── 📄 README.md                          # This file
├── 📄 COMPLETE_IMPLEMENTATION_GUIDE.md   # Step-by-step tutorial
│
├── 📁 01_data/
│   ├── raw/                              # Original datasets
│   │   └── Sample - Superstore.csv
│   └── processed/                        # Transformed data
│       ├── dim_date.csv
│       ├── dim_products.csv
│       ├── dim_customers.csv
│       ├── fact_sales.csv
│       └── fact_inventory.csv
│
├── 📁 02_database/
│   ├── schema/
│   │   └── 01_create_tables.sql          # DDL for star schema
│   └── queries/
│       └── 05_business_queries.sql       # Analytical queries
│
├── 📁 03_python_scripts/
│   ├── 01_data_exploration.py            # Initial data profiling
│   ├── 02_transform.py                   # ETL pipeline
│   ├── 03_generate_inventory.py          # Synthetic data generator
│   └── requirements.txt                  # Python dependencies
│
├── 📁 04_power_bi/
│   ├── 04_power_bi_dax_measures.txt      # All DAX formulas
│   └── screenshots/                      # Dashboard previews
│
└── 📁 05_documentation/
    └── PROJECT_STRUCTURE.md              # Folder organization guide
```

---

## 🚀 **Installation Guide**

### **Prerequisites**
- PostgreSQL 15+ installed
- Python 3.9+ installed
- Power BI Desktop installed
- Git installed

### **Step 1: Clone Repository**
```bash
git clone https://github.com/yourusername/retail-analytics-project.git
cd retail-analytics-project
```

### **Step 2: Set Up Python Environment**
```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# Install dependencies
pip install -r 03_python_scripts/requirements.txt
```

### **Step 3: Download Dataset**
1. Go to: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
2. Download `Sample - Superstore.csv`
3. Place in `01_data/raw/` folder

### **Step 4: Create Database**
```bash
# Open PostgreSQL command line
psql -U postgres

# Create database
CREATE DATABASE retail_analytics_db;
\q
```

### **Step 5: Run ETL Pipeline**
```bash
cd 03_python_scripts

# Step 1: Explore data
python 01_data_exploration.py

# Step 2: Transform data
python 02_transform.py

# Step 3: Generate inventory data
python 03_generate_inventory.py
```

### **Step 6: Load Data into Database**
1. Open pgAdmin 4
2. Connect to `retail_analytics_db`
3. Execute `02_database/schema/01_create_tables.sql`
4. Use COPY commands to load CSV files (see COMPLETE_IMPLEMENTATION_GUIDE.md)

### **Step 7: Open Power BI Dashboard**
1. Open Power BI Desktop
2. Get Data → PostgreSQL
3. Server: `localhost`, Database: `retail_analytics_db`
4. Load all tables
5. Create relationships (fact → dimensions)
6. Add DAX measures from `04_power_bi/04_power_bi_dax_measures.txt`

---

## 📊 **Usage**

### **Running Analytical Queries**
```sql
-- Example: Top 10 products by revenue
SELECT 
    p.product_name,
    SUM(s.sales_amount) as revenue
FROM retail_analytics.fact_sales s
JOIN retail_analytics.dim_products p ON s.product_key = p.product_key
GROUP BY p.product_name
ORDER BY revenue DESC
LIMIT 10;
```

### **Dashboard Interactions**
- **Filters:** Use year, category, region slicers
- **Drill-Down:** Click on chart elements to filter other visuals
- **Export:** File → Export → PDF or PowerPoint

---

## 🖼️ **Dashboard Preview**

### **Executive Overview Page**
![Executive Dashboard](04_power_bi/screenshots/dashboard_page1.png)

*Key Metrics: Revenue, Profit, Margin, Orders with trend analysis*

### **Sales Deep Dive Page**
![Sales Analysis](04_power_bi/screenshots/dashboard_page2.png)

*Product performance, regional breakdown, customer segments*

### **Inventory Intelligence Page**
![Inventory Dashboard](04_power_bi/screenshots/dashboard_page3.png)

*Stock levels, stockout alerts, turnover ratios*

*(Note: Screenshots to be added after dashboard completion)*

---

## 📖 **Key Learnings**

### **Technical Skills Developed**
✅ **Data Modeling:** Designed star schema for OLAP workloads  
✅ **SQL Mastery:** Window functions, CTEs, complex joins  
✅ **Python ETL:** Pandas transformations, data validation  
✅ **DAX Expertise:** Time intelligence, CALCULATE, filter context  
✅ **Performance Tuning:** Indexes, query optimization  

### **Business Acumen**
✅ Understanding retail KPIs (LTV, turnover, margin)  
✅ Translating business requirements to technical specs  
✅ Data storytelling through visualizations  
✅ Stakeholder communication  

### **Project Management**
✅ Structured folder organization  
✅ Version control with Git  
✅ Comprehensive documentation  
✅ Testing and validation workflows  

---

## 🔮 **Future Enhancements**

### **Phase 2 (Planned)**
- [ ] Add predictive analytics (sales forecasting)
- [ ] Implement machine learning for customer churn prediction
- [ ] Real-time data streaming with Apache Kafka
- [ ] Deploy to cloud (Azure/AWS)
- [ ] Add REST API for programmatic access
- [ ] Create mobile-responsive dashboard

### **Phase 3 (Ideas)**
- [ ] A/B testing framework for pricing
- [ ] Recommendation engine for cross-selling
- [ ] Natural language querying (Q&A)
- [ ] Automated anomaly detection

---

## 🤝 **Contributing**

Contributions welcome! Please:
1. Fork the repository
2. Create feature branch (`git checkout -b feature/YourFeature`)
3. Commit changes (`git commit -m 'Add YourFeature'`)
4. Push to branch (`git push origin feature/YourFeature`)
5. Open Pull Request

---

## 👨‍💻 **Author**

**Your Name**  
📧 Email: your.email@example.com  
💼 LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)  
🐙 GitHub: [@yourusername](https://github.com/yourusername)

---

## 📄 **License**

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 **Acknowledgments**

- Dataset: [Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) by Vivek Patel on Kaggle
- Inspired by real-world analytics challenges at Fortune 500 retailers
- Thanks to the open-source community for tools and libraries

---

## 📚 **References**

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Pandas User Guide](https://pandas.pydata.org/docs/)
- [Power BI DAX Guide](https://dax.guide/)
- [Star Schema Best Practices](https://www.kimballgroup.com/)

---

## 📞 **Support**

Having issues? Please:
1. Check the [COMPLETE_IMPLEMENTATION_GUIDE.md](COMPLETE_IMPLEMENTATION_GUIDE.md)
2. Review [Common Issues](#common-issues) section
3. Open an [Issue](https://github.com/yourusername/retail-analytics-project/issues)

---

### **Common Issues**

| Issue | Solution |
|-------|----------|
| PostgreSQL connection error | Verify pg_hba.conf allows local connections |
| Python package install fails | Use `pip install --upgrade pip` first |
| Power BI can't connect | Check firewall, verify PostgreSQL service running |
| DAX measure returns BLANK | Verify table relationships are active |

