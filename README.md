# 📊 SQL Analytics Portfolio

> A collection of SQL queries demonstrating data analysis, KPI calculation, and reporting skills.

---

## 📁 Queries

### 1. Operational Failure Analysis
```sql
-- Total failures by team and type, with percentage distribution
SELECT 
    time AS team,
    ocorrencia AS failure_type,
    COUNT(*) AS total_failures,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY time), 1) AS pct_of_team
FROM failures
WHERE mes = 2 AND ano = 2026
GROUP BY time, ocorrencia
ORDER BY time, total_failures DESC;
```

### 2. Top Representatives with Most Failures
```sql
-- Top 5 reps per team leader with failure count
WITH ranked AS (
    SELECT 
        tl,
        ldap AS rep,
        COUNT(*) AS total,
        ROW_NUMBER() OVER (PARTITION BY tl ORDER BY COUNT(*) DESC) AS rank
    FROM failures
    WHERE mes = 2 AND ano = 2026
    GROUP BY tl, ldap
)
SELECT tl, rep, total
FROM ranked
WHERE rank <= 5
ORDER BY tl, rank;
```

### 3. Week-over-Week Variation
```sql
-- Weekly failure count with % variation vs previous week
WITH weekly AS (
    SELECT 
        semana,
        COUNT(*) AS total
    FROM failures
    WHERE ano = 2026
    GROUP BY semana
)
SELECT 
    w.semana,
    w.total,
    LAG(w.total) OVER (ORDER BY w.semana) AS prev_week,
    ROUND(
        (w.total - LAG(w.total) OVER (ORDER BY w.semana)) * 100.0 
        / NULLIF(LAG(w.total) OVER (ORDER BY w.semana), 0), 1
    ) AS variation_pct
FROM weekly w
ORDER BY w.semana;
```

### 4. Daily Failure Trend
```sql
-- Daily failure count for trend analysis
SELECT 
    data AS date,
    COUNT(*) AS total_failures,
    COUNT(DISTINCT ldap) AS unique_reps,
    COUNT(DISTINCT tl) AS tls_affected
FROM failures
WHERE mes = 2 AND ano = 2026
GROUP BY data
ORDER BY data;
```

### 5. Recurring Reps Detection (Abuse Analysis)
```sql
-- Reps appearing in top 3 failures for 3+ consecutive weeks
WITH weekly_top AS (
    SELECT 
        semana,
        ldap,
        COUNT(*) AS total,
        ROW_NUMBER() OVER (PARTITION BY semana ORDER BY COUNT(*) DESC) AS rank
    FROM failures
    WHERE ano = 2026
    GROUP BY semana, ldap
),
top3 AS (
    SELECT semana, ldap, total
    FROM weekly_top
    WHERE rank <= 3
)
SELECT 
    ldap,
    COUNT(DISTINCT semana) AS weeks_in_top3,
    SUM(total) AS total_failures
FROM top3
GROUP BY ldap
HAVING COUNT(DISTINCT semana) >= 3
ORDER BY weeks_in_top3 DESC;
```

### 6. Failure Type Distribution by Month
```sql
-- Pivot-style analysis of failure types across months
SELECT 
    ocorrencia AS failure_type,
    SUM(CASE WHEN mes = 1 THEN 1 ELSE 0 END) AS jan,
    SUM(CASE WHEN mes = 2 THEN 1 ELSE 0 END) AS feb,
    SUM(CASE WHEN mes = 3 THEN 1 ELSE 0 END) AS mar,
    COUNT(*) AS total
FROM failures
WHERE ano = 2026
GROUP BY ocorrencia
ORDER BY total DESC;
```

---

## 🛠️ Tools

- SQL (standard)
- BigQuery (Google Cloud)
- Google Sheets (as data source)

---

## 👤 Author

**Vitor Hugo Santos**
- [LinkedIn](https://www.linkedin.com/in/vhsantos-data)
- [GitHub](https://github.com/vhsantos-data)
