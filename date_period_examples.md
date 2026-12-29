# Representative Date Period Examples

## Calculation rules

- **RX Start date:** the entered start date.
- **RX End date:** 51 weeks and 6 days after the start date.
- A 52-week RX period contains 364 calendar days, so period starts and ends are counted inclusively.
- Period length options:
  - 3 months = 13 weeks
  - 6 months = 26 weeks
  - 12 months = 52 weeks
  - Custom length = entered number of weeks
- The number of periods is the greatest whole number that fits in 364 days:
  `floor(364 / period_days)`.
- Each period is continuous, with the next period starting on the day after the previous period ends.

## 07/14/2026 example

**RX range:** 07/14/2026 through 07/12/2027

| Period length | Period count | Period ranges |
|---|---:|---|
| 3 months / 13 weeks | 4 | 07/14/2026-10/12/2026; 10/13/2026-01/11/2027; 01/12/2027-04/12/2027; 04/13/2027-07/12/2027 |
| 6 months / 26 weeks | 2 | 07/14/2026-01/11/2027; 01/12/2027-07/12/2027 |
| 12 months / 52 weeks | 1 | 07/14/2026-07/12/2027 |
| Custom 20 weeks | 2 | 07/14/2026-11/30/2026; 12/01/2026-04/19/2027 |
| Custom 8 weeks | 6 | 07/14/2026-09/07/2026; 09/08/2026-11/02/2026; 11/03/2026-12/28/2026; 12/29/2026-02/22/2027; 02/23/2027-04/19/2027; 04/20/2027-06/14/2027 |

The last 8-week period ends before the RX End date because only whole periods can fit within the RX period.

## Leap-day and leap-year examples

### Starting on 02/28/2024

**RX range:** 02/28/2024 through 02/25/2025

| Period length | Period count | Period ranges |
|---|---:|---|
| 3 months / 13 weeks | 4 | 02/28/2024-05/28/2024; 05/29/2024-08/27/2024; 08/28/2024-11/26/2024; 11/27/2024-02/25/2025 |
| 6 months / 26 weeks | 2 | 02/28/2024-08/27/2024; 08/28/2024-02/25/2025 |
| 12 months / 52 weeks | 1 | 02/28/2024-02/25/2025 |

### Starting on leap day: 02/29/2024

**RX range:** 02/29/2024 through 02/26/2025

| Period length | Period count | Period ranges |
|---|---:|---|
| 3 months / 13 weeks | 4 | 02/29/2024-05/29/2024; 05/30/2024-08/28/2024; 08/29/2024-11/27/2024; 11/28/2024-02/26/2025 |
| 6 months / 26 weeks | 2 | 02/29/2024-08/28/2024; 08/29/2024-02/26/2025 |
| 12 months / 52 weeks | 1 | 02/29/2024-02/26/2025 |

## Year-end examples

### Starting on 12/31/2024

**RX range:** 12/31/2024 through 12/29/2025

| Period length | Period count | Period ranges |
|---|---:|---|
| 3 months / 13 weeks | 4 | 12/31/2024-03/31/2025; 04/01/2025-06/30/2025; 07/01/2025-09/29/2025; 09/30/2025-12/29/2025 |
| 6 months / 26 weeks | 2 | 12/31/2024-06/30/2025; 07/01/2025-12/29/2025 |
| 12 months / 52 weeks | 1 | 12/31/2024-12/29/2025 |

### Starting on 12/31/2025

**RX range:** 12/31/2025 through 12/29/2026

| Period length | Period count | Period ranges |
|---|---:|---|
| 3 months / 13 weeks | 4 | 12/31/2025-03/31/2026; 04/01/2026-06/30/2026; 07/01/2026-09/29/2026; 09/30/2026-12/29/2026 |
| 6 months / 26 weeks | 2 | 12/31/2025-06/30/2026; 07/01/2026-12/29/2026 |
| 12 months / 52 weeks | 1 | 12/31/2025-12/29/2026 |
