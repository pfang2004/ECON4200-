# Sponge or Radiation? Who Gains from High-Speed Rail across the Hong Kong–Shenzhen Border

Code and data for our ECON4200 senior seminar paper (Phoebe Fang, Zhou Yukun, Lin Ziyu Charlotte).
We estimate how the Guangzhou–Shenzhen–Hong Kong Express Rail Link (opened September 2018) changed
second-hand housing prices near its stations in Hong Kong (West Kowloon) and Shenzhen (Futian and
Shenzhen North), and which price tiers gained.

## Repository structure

```
hk_scaled/
  HK_model1.ipynb                          Model 1 (DID) + triple difference + appendix checks
  HK_model2.ipynb                          Model 2 (four-period DID)
  HK_model3.ipynb                          Model 3 (continuous treatment: distance × ridership)
  hk_regression_ready_tiered.csv           input for HK_model1
  hk_regression_ready_extended_tiered.csv  input for HK_model2
  hk_regression_ready_throughput.csv       input for HK_model3
shenzhen_scaled/
  Shenzhen_model1.ipynb                          Model 1 (DID) + triple difference + appendix checks
  Shenzhen_model2.ipynb                          Model 2 (four-period DID)
  shenzhen_regression_ready_tiered.csv           input for Shenzhen_model1
  shenzhen_regression_ready_extended_tiered.csv  input for Shenzhen_model2
```

## How to run

1. Install Python 3.11+ and the packages:
   ```
   pip install numpy pandas statsmodels jupyter
   ```
   (Tested with pandas 3.0, numpy 2.4, statsmodels 0.15.)
2. Open each notebook **from inside its own folder**: the notebooks load their CSV by relative path.
3. Run all cells top to bottom. The notebooks are independent and can be run in any order.

## Data

- **Hong Kong:** second-hand transactions from 28Hse. **Shenzhen:** second-hand transactions from Beike.
  Both cover only deals made through the platforms' agencies; new-build sales are not included.
- **Model 3 series:** monthly West Kowloon Station passenger throughput, one-month HIBOR
  and the Buyer's Stamp Duty rate (15% / 7.5% / 0%).
- Raw scraped records are not redistributed; the files here are the cleaned, estate-level regression samples.

### Key variables

| Variable | Meaning |
|---|---|
| `near` | 1 if the estate is less than 3.5 km from the nearest HSR station; 0 if 8 km or more (3.5–8 km excluded) |
| `post` | 1 for sales after the line opened (HK: from 1 Sep 2018; SZ: from 23 Sep 2018) |
| `period` | pre / opening / suspension / reopening (opening: Sep 2018 – Jan 2020; suspension: Jan 2020 – Jan 2023; reopening: Jan 2023 onward) |
| `log_price_per_sqft` / `log_price_per_sqm` | dependent variable: log price per unit area (HKD per sq ft / RMB per m²) |
| `distance_km` | distance from the estate to the nearest station |
| `price_tier` | estate's baseline price tier (Upper 10% / 10%–50% / 50%–90% / Lower 10%; `-` = no usable baseline) |
| `throughput_100k`, `hibor`, `bsd_rate` | Model 3 time series (100k passengers per month; percentage points) |
