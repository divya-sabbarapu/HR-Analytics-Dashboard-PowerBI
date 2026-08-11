# Recommended DAX Measures

The supplied PBIX already contains model fields such as `Attrition Count` and `Attrition Rate %`.
The measures below are clean, reusable versions you can keep as documentation or recreate in Power BI if needed.

```DAX
Total Employees =
COUNTROWS('HR_Analytics-4')

Attrition Count =
CALCULATE(
    COUNTROWS('HR_Analytics-4'),
    'HR_Analytics-4'[Attrition] = "Yes"
)

Attrition Rate % =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)

Active Employees =
CALCULATE(
    COUNTROWS('HR_Analytics-4'),
    'HR_Analytics-4'[Attrition] = "No"
)

Average Age =
AVERAGE('HR_Analytics-4'[Age])

Average Years at Company =
AVERAGE('HR_Analytics-4'[YearsatCompany])
```

## Important
If the PBIX already contains measures with the same names, do not create duplicate measures. Use the existing model measures or rename the new ones.
