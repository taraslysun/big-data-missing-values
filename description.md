

# Missing Values Visualization — Approach Summary

### **Motivations**

Missing data is one of the most common and subtle sources of bias in real-world analytics.
Simple summary statistics rarely reveal *where* or *how severely* data gaps appear.
A visual overview helps:

* Identify **which features** have problematic sparsity (columns with high % missing).
* Detect **row-level incompleteness** (are some records unusable?).
* Expose **systematic patterns** — e.g., certain neighborhoods or property types with higher missingness in the Airbnb dataset.
  Visual diagnostics guide informed actions: whether to impute, drop, or further investigate the data generation process.

---

### **Key Ideas**

We visualize missingness from three complementary angles:

1. **Column-wise bar chart:**
   Displays percentage of missing values per feature (sorted descending).
   → Highlights attributes most affected by missingness.
2. **Row-wise histogram:**
   Shows how many fields are missing in each record.
   → Reveals whether incompleteness is uniform or concentrated in a subset of rows.
3. **Group-wise heatmap:**
   Aggregates % missing by a categorical dimension (e.g., `neighbourhood_cleansed`).
   → Surfaces structural patterns such as data collection gaps tied to geography.

The computation is done in **PySpark** for scalability: each visualization aggregates minimal summary tables that are small enough for local rendering with **Seaborn/Matplotlib** or Databricks dashboards.

---

### **Limitations**

* **Assumptions:**
  Only `null`, `NaN`, and empty strings `""` are treated as missing. Domain-specific placeholders (e.g., `"N/A"`) require custom handling.
* **Scalability:**
  Aggregations scale linearly with data size, but the final `toPandas()` conversion limits charting to moderate column counts (≈ tens, not thousands).
* **Interpretation:**
  Visualization shows *extent*, not *cause* of missingness. Further statistical tests (MCAR/MAR/MNAR) would be needed for causal insights.
* **Static plots:**
  The Python version is static; richer interactivity (hover, filtering) would require a dashboard tool like Databricks SQL or Plotly Dash.

---

### **Design Decisions**

* **Color:**
  Diverging palettes (`coolwarm`, `viridis`, `YlOrRd`) were chosen for perceptual clarity: warmer colors signify more missingness.
* **Scale:**
  Percentages are normalized to total rows for easy comparison across tables.
* **Interactivity:**
  Databricks dashboards can use the same aggregated tables with `display()` for live filtering or refreshing on new data.
* **Reusability:**
  All visualizations are packaged as reusable functions (`plot_missing_by_column`, `plot_missing_row_histogram`, `plot_missing_heatmap_by_group`) callable for any Spark table (e.g., `airbnb.raw.listings`, `airbnb.raw.calendar`, etc.).


