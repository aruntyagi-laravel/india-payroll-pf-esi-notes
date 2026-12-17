# Indian Payroll: PF, ESI and PT Calculation Notes for Developers

Logic notes for developers building payroll modules for Indian companies. Wage ceilings, rates and slabs change; keep them in configuration tables and confirm current values with a payroll consultant. Nothing here is legal advice.

## Provident Fund (PF)

- Calculated on PF wages (usually basic + DA), not gross
- Employee and employer contributions are usually a percentage of PF wages
- Many companies cap PF wages at the statutory ceiling unless the employee opts for contribution on full wages
- Employer share is split between EPF and EPS; EPS has its own wage ceiling
- Store: pf_wage_ceiling, employee_rate, employer_rate, eps_rate, eps_ceiling, plus a per-employee flag for higher contribution

## ESI

- Applies when gross wages are at or below the ESI wage limit
- Eligibility is decided for a contribution period; an employee who crosses the limit mid-period usually stays covered until it ends
- Store: esi_wage_limit, employee_rate, employer_rate, contribution periods

## Professional Tax (PT)

- State-specific slabs; some states have none
- Some states have a different amount in one month of the year
- Store slabs per state with effective dates, and the employee's work state

## Design tips

```text
payroll_rules(id, rule_type, state_code, effective_from, effective_to, params_json)
```

- Never hardcode rates in code; resolve the rule effective on the pay period date
- Keep a snapshot of the rules used for each payslip so past payslips can be reproduced
- Generate statutory return files (PF ECR, ESI) from the same calculated data

---

Written by Arun Tyagi, Laravel developer in Noida, India. I build payroll systems for Indian businesses: [payroll management software](https://aruntyagi.com/solutions/payroll-management-system). Website: [aruntyagi.com](https://aruntyagi.com/)
