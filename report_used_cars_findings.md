# Used Car Pricing — Findings & Recommendations

## Business Question
Which features most influence used-car prices, and how should a dealership adjust **acquisition** and **pricing** strategies accordingly?

## What Consumers Value (Most → Less)
- **Lower age** and **lower mileage**: strongest negative drivers of price.
- **Body style & capability**: **SUVs/Trucks** and **AWD/4×4** typically command premiums.
- **Brand effects**: certain brands retain value better; confirm via Ridge/Lasso coefficients.
- **Condition & Title**: better **condition** and **clean titles** increase price.
- **Fuel/Powertrain**: **Hybrid/Electric** premiums can be region-sensitive; check state interactions.

## Modeling (Brief)
- Models: **OLS**, **Ridge**, **Lasso** with k-fold validation and light grid search.
- Metrics: **RMSE** (primary, dollars) and **R²** (variance explained).
  - **OLS** → RMSE: 7,861 ; R²: 0.622
  - **Ridge (α=0.3)** → RMSE: 7,861 ; R²: 0.622
  - **Lasso (α=0.003)** → RMSE: 7,861 ; R²: 0.622

## Actions for Dealers
1. **Acquisition**: Favor **newer, low-mileage** units, especially **SUVs/Trucks** with **AWD/4×4** and **clean titles**.
2. **Pricing**: Use the model’s predicted price ± **RMSE** as a confidence band; price near the upper band for **excellent/like-new** condition.
3. **Listings**: Emphasize **condition**, **drivetrain**, **title**, and **service history** in the first 140 characters.
4. **Regional Strategy**: Where feasible, **cross-list** in higher-value states/regions discovered by the model.
5. **Inventory Mix**: Maintain a healthy proportion of **high-retention brands** validated by coefficients.


