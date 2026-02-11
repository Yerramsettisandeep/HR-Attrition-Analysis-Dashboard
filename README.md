# HR Attrition Analysis Dashboard

## 📖 Project Story

Employee attrition is silently draining organizational productivity and increasing operational costs. But where exactly are we losing our talent? And more importantly, why?

This Power BI dashboard transforms raw HR data into a compelling visual story, revealing hidden patterns in our workforce turnover. By analyzing 1,416 employees across departments, roles, and demographics, we uncovered critical insights that move HR from reactive reporting to proactive retention strategy.

---

## 1. Business Problem

Organizations lose valuable talent without understanding the root causes. Traditional HR reports fail to identify:
- Which employee segments are most vulnerable to attrition
- Whether attrition is driven by compensation, satisfaction, or career stagnation
- How to allocate retention budgets effectively

**Solution**: A comprehensive Power BI dashboard that provides executive-level visibility and actionable insights.


---
<img width="1366" height="768" alt="Screenshot (134)" src="https://github.com/user-attachments/assets/1a5c569b-bf39-4c8f-8fc8-9724f7599fcf" />

<img width="1366" height="768" alt="Screenshot (135)" src="https://github.com/user-attachments/assets/fef2eafd-0f10-499c-914e-0ebc365c078a" />

## 2. Key Metrics Overview

| Metric | Value | Status |
|--------|-------|--------|
| **Total Headcount** | 1,416 employees | 📊 Baseline |
| **Employees Lost** | 229 employees | ⚠️ Critical |
| **Attrition Rate** | 16.17% | 🔴 High Risk |
| **Active Workforce** | 1,187 employees | ✅ Retained |

---

## 3. Dashboard Architecture

**Page 1: Executive Overview**
- High-level workforce health metrics
- Gender and department filters
- Attrition by tenure, age, department, and gender

**Page 2: Role & Compensation Insights**
- Marital status and salary impact
- Job level and role-specific patterns
- Job satisfaction correlation

---

## 4. Department Analysis

| Department | Attrition Rate |
|-----------|---------------|
| Sales | 21% 🔴 |
| Human Resources | 19% 🟠 |
| Research & Development | 14% 🟡 |

**What This Tells Us**: Sales and HR departments are bleeding talent at alarming rates, suggesting leadership challenges or unrealistic workload expectations.

---

## 5. Tenure Breakdown - The Early Exit Crisis

| Tenure Group | Employees Lost |
|-------------|---------------|
| 0-2 years | 73 🔴 |
| 7-10 years | 53 |
| 2-5 years | 46 |
| 5-7 years | 38 |
| 10+ years | 19 ✅ |

**Critical Finding**: Over **31% of all attrition** happens in the first 2 years. We're losing people before they're even settled.

---

## 6. Age Group Vulnerability

| Age Group | Attrition Rate |
|-----------|---------------|
| 18-25 years | 37% 🔴 |
| 26-35 years | 19% 🟠 |
| 55+ years | 18% |
| 46-55 years | 12% |
| 36-45 years | 9% ✅ |

**The Young Talent Drain**: Our youngest employees (18-25) are leaving at **4x the rate** of our most stable age group (36-45).

---

## 7. Gender Patterns

| Gender | Attrition Rate |
|--------|---------------|
| Male | 17% |
| Female | 15% |

**Insight**: Male employees show slightly elevated attrition, warranting gender-specific engagement strategies.

---

## 8. Marital Status Factor

| Status | Attrition Rate |
|--------|---------------|
| Single | 26% 🔴 |
| Married | 12% |
| Divorced | 10% ✅ |

**Mobility Matters**: Single employees are **2.6x more likely** to leave than divorced employees.

---

## 9. High-Risk Job Roles

| Job Role | Employees Lost |
|----------|---------------|
| Laboratory Technician | 60 🔴 |
| Sales Executive | 55 🔴 |
| Research Scientist | 44 🟠 |
| Sales Representative | 33 🟠 |
| Human Resources | 12 |
| Healthcare Representative | 9 |
| Manufacturing Director | 9 |
| Manager | 5 |
| Research Director | 2 ✅ |

**Pattern**: Technical and sales roles dominate attrition - likely due to repetitive work or high-pressure targets.

---

## 10. Compensation Reality Check

| Salary Band | Attrition % (of segment) | Share of Total Attrition |
|-------------|------------------------|------------------------|
| Low | 56.9% 🔴 | 29% |
| Medium | 22.8% | 12% |
| High | 20.2% ✅ | 10% |

**Money Talks**: Lower salary bands contribute to **29% of total attrition** despite representing a smaller workforce segment.

---

## 11. Job Level Analysis

| Job Level | Attrition Rate |
|-----------|---------------|
| Level 1 (Entry) | 27% 🔴 |
| Level 2 | 14% 🟠 |
| Level 3 | 10% |
| Level 4 | 5% ✅ |
| Level 5 | 8% |

**Career Ladder Problem**: Entry-level employees face **5.4x higher attrition** than Level 4 - clear career paths are missing.

---

## 12. Job Satisfaction Impact

| Satisfaction Score | Attrition Rate |
|-------------------|---------------|
| 1 (Lowest) | 23% 🔴 |
| 2 | 17% 🟠 |
| 3 | 17% 🟠 |
| 4 (Highest) | 11% ✅ |

**The Happiness Factor**: Low satisfaction **doubles attrition risk** compared to high satisfaction.

---

## 🔍 Key Observations

### What The Data Reveals:

1. **Onboarding Failure**: 73 employees (32% of attrition) leave within 2 years - our onboarding isn't working

2. **Young Talent Crisis**: Employees aged 18-25 show 37% attrition - they're using us as a stepping stone

3. **Department Inequality**: Sales (21%) and HR (19%) lose talent at nearly 2x the rate of R&D (14%)

4. **Compensation Gap**: Low salary employees leave at 56.9% rate - we're not competitive

5. **Role-Specific Bleeding**: Laboratory Technicians (60 losses) and Sales Executives (55 losses) need urgent intervention

6. **Single = Mobile**: Single employees (26% attrition) have no ties keeping them - engagement must compensate

7. **Entry-Level Exodus**: Level 1 employees (27% attrition) see no growth path - promotion clarity needed

8. **Satisfaction Matters**: Bottom satisfaction quartile has 2x attrition - culture and management need fixing

---

## 💡 Strategic Insights

### What This Means For The Business:

**Insight 1: The "First Two Years" Problem**
- **Cost**: Losing 73 employees before ROI on training investment
- **Root Cause**: Gap between job expectations and reality, weak manager relationships
- **Impact**: Continuous recruitment costs, knowledge drain, team instability

**Insight 2: Compensation Is Non-Negotiable**
- **Cost**: 29% of attrition from low salary bands despite market competitiveness claims
- **Root Cause**: Salary growth not matching inflation or market rates
- **Impact**: Bottom-tier talent pool, reputation damage, competitive disadvantage

**Insight 3: Sales & HR Departments Need Help**
- **Cost**: Losing 1 in 5 employees annually in these critical functions
- **Root Cause**: Likely high pressure, poor work-life balance, or toxic leadership
- **Impact**: Customer relationships suffer, recruitment pipeline breaks, institutional knowledge lost

**Insight 4: Career Progression Blackhole**
- **Cost**: Entry-level employees leaving at 27% because they can't see their future here
- **Root Cause**: No clear promotion criteria, slow advancement, limited skill development
- **Impact**: Perpetual junior workforce, inability to build internal leadership pipeline

**Insight 5: Age-Based Engagement Failure**
- **Cost**: 18-25 age group (37% attrition) not finding meaning or growth
- **Root Cause**: One-size-fits-all engagement strategy ignoring generational needs
- **Impact**: Missing out on digital-native innovation, poor employer brand among youth

**Insight 6: Job Satisfaction = Early Warning System**
- **Cost**: Satisfaction Level 1 employees are 2x more likely to leave
- **Root Cause**: Poor manager relationships, lack of recognition, limited autonomy
- **Impact**: Preventable attrition - these signals appear before resignation
