# Policy-ROI-Prioritizer-for-Global-Mental-Health

## 📝 Project Overview
This project provides a data-driven framework to help policymakers, funders, and system planners prioritize mental health investments.  
By using country-level disorder prevalence and DALY burden, the model produces a severity ranking that identifies where each dollar of investment will generate the highest impact.

## 🎯 Business Value
- Supports evidence-based policy prioritization
- Helps direct the *first wave* of funding toward under-treated, high-burden disorders
- Aligns with WHO frameworks and real-world governance workflows
- Enables cross-country comparison and tracking over time

## 🧱 Dataset & Schema
The database contains six 3NF tables after normalization:
1. `entity_code` – country and code mapping  
2. `year_bin` – five-year time windows for trend analysis  
3. `mental_illness_prevalence` – disorder-level prevalence rates  
4. `burden_by_illness` – DALY burden by disorder  
5. `anxiety_disorders_treatment` – treatment coverage comparison  
6. `entity_to_region_mapping` – continent and region classification

## 🔗 Key Relationships
- Severity Ratio = DALYs ÷ Prevalence
- Prevalence ↔ Burden used to compute severity
- Region mapping enables geographic benchmarking
- Treatment table adds service gap context

## 🧠 Intended Users
- Policymakers (priority-setting & coverage expansion)
- Funders & development banks (investment cases)
- Health system managers (care pathway planning)
- Researchers & academic partners

## 📈 Expected Outcomes
- A ranked list of disorders per country
- Clear guidance on “where to scale first”
- Support for tracking improvement over time
- Alignment with WHO accountability indicators

## ✅ Next Steps
- [ ] Add visualization layer (severity dashboard)
- [ ] Publish example prioritization results
- [ ] Expand to additional treatment datasets
- [ ] Build automated scoring pipeline
