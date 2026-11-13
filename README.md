# U.S. minimum wage and sales tax by state, 2026

Two small, clean datasets for all 50 states and the District of Columbia, compiled from official sources and checked by hand:

| File | What it contains |
|---|---|
| [`data/minimum-wage-2026.csv`](data/minimum-wage-2026.csv) · [`.json`](data/minimum-wage-2026.json) | State minimum wage, tipped-employee rule, minimum cash wage and maximum tip credit, with notes for states with regional or employer-size rates |
| [`data/sales-tax-2026.csv`](data/sales-tax-2026.csv) · [`.json`](data/sales-tax-2026.json) | Statewide sales tax rate, whether local taxes apply, and the lowest and highest combined rate where the state publishes it, with a link to each state's official source and local rate lookup |

## Sources

- **Minimum wage:** U.S. Department of Labor, Wage and Hour Division, [State Minimum Wage Laws](https://www.dol.gov/agencies/whd/minimum-wage/state) and [Minimum Wages for Tipped Employees](https://www.dol.gov/agencies/whd/state/minimum-wage/tipped), retrieved November 2026. The federal minimum wage is $7.25 and the federal minimum cash wage for tipped employees is $2.13.
- **Sales tax:** each state's department of revenue; the `source` column links to the exact page. Combined-rate ranges come from the state's own rate tables (for example CDTFA for California, the Washington DOR quarterly table, the Texas Comptroller and New York Publication 718).

Rates change: minimum wages in many states rise on January 1 or July 1, and local sales tax rates change quarterly in some states. Check the linked official source before relying on a figure.

## Field notes

- `tipped_rule`: `full_minimum_wage_before_tips` (tips cannot count toward the minimum), `tip_credit_allowed` (the employer may pay `tipped_cash_wage` and count up to `max_tip_credit` of tips), or `varies` (New York, by region and employer type).
- `minimum_wage` is the general state rate; where it varies by region (New York, Oregon) the standard or lower-region rate is given and the others are in `notes`.

## License

Free to use under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): please credit **PaycheckGauge** with a link to https://paycheckgauge.com.

The same data, with take-home pay at the minimum wage in every state and calculators with the rates filled in, is at [paycheckgauge.com/minimum-wage-by-state](https://paycheckgauge.com/minimum-wage-by-state/) and [paycheckgauge.com/sales-tax-calculator](https://paycheckgauge.com/sales-tax-calculator/).
