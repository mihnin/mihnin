[← Portfolio](https://github.com/mihnin)　·　[Русский](working-capital.ru.md)　·　[BaseModel results](https://github.com/mihnin/BaseModel#results)

# When would I question a better forecast?

**The ensemble had the lower annual error, but it lost in five months.** That distinction matters when treasury has to plan for a specific month.

This is a **synthetic** BaseModel example for 2025. Net working capital here means inventory plus trade receivables less trade payables. All amounts below are in **RUB millions**. Each forecast used only history available through the preceding month. The baseline repeats that month’s actual value.

### Two decisions I would take to the planning meeting

- **January.** Actual working capital was 524.28. Carrying December forward put us 42.96 too high. The ensemble cut that gap to 22.59. I’d ask treasury how much error the plan could absorb.
- **July.** The ensemble forecast 626.00 against an actual 716.97, an underestimate of 90.97. The baseline missed by 75.06. I’d check inventory, collections and supplier payment terms before attributing the gap to any one driver.

### Check the 12 forecasts

Error equals forecast minus actual. A negative value means the forecast fell short. **Bold** marks the smaller absolute error in each row.

| 2025 | Actual | Ensemble | Baseline | Ensemble error | Baseline error |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Jan | 524.28 | 546.87 | 567.24 | **+22.59** | +42.96 |
| Feb | 582.82 | 596.88 | 524.28 | **+14.06** | −58.54 |
| Mar | 581.87 | 593.98 | 582.82 | +12.11 | **+0.95** |
| Apr | 642.52 | 613.45 | 581.87 | **−29.07** | −60.65 |
| May | 621.61 | 673.08 | 642.52 | +51.47 | **+20.91** |
| Jun | 641.91 | 605.92 | 621.61 | −35.99 | **−20.30** |
| Jul | 716.97 | 626.00 | 641.91 | −90.97 | **−75.06** |
| Aug | 608.43 | 661.07 | 716.97 | **+52.64** | +108.54 |
| Sep | 626.66 | 590.02 | 608.43 | −36.64 | **−18.23** |
| Oct | 568.33 | 540.61 | 626.66 | **−27.72** | +58.33 |
| Nov | 521.02 | 567.46 | 568.33 | **+46.44** | +47.31 |
| Dec | 600.69 | 545.45 | 521.02 | **−55.24** | −79.67 |

The ensemble was closer in **7 of 12 months**. Its largest underestimate occurred in July.

Weighted absolute percentage error (WAPE) divides the sum of absolute errors by the sum of absolute actuals. Using the rounded numbers above gives the same two-decimal percentages as the application export.

| Method | Absolute errors, total | Absolute actuals, total | WAPE |
| :--- | ---: | ---: | ---: |
| Ensemble | 474.94 | 7,237.11 | **6.56%** |
| Previous month | 591.45 | 7,237.11 | 8.17% |

The **1.61 percentage point** improvement measures forecast accuracy in this example. A savings estimate would also need the cost of overestimating and underestimating working capital.

[See the full five-indicator test](https://github.com/mihnin/BaseModel#results)　·　[Watch the short demo · 1:29](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-Brief-EN.mp4)
