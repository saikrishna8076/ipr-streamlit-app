# ipr-streamlit-app
# IPR Curve Analysis App

An interactive Streamlit application for generating **Inflow Performance Relationship (IPR)** curves using three industry-standard methods — Simple (Constant J), Vogel, and Fetkovich — with support for future IPR prediction, real field data, and custom well test uploads.

## What is IPR?

The Inflow Performance Relationship describes how much oil a well can produce (Qo) at a given flowing bottomhole pressure (Pwf). It's a core tool in petroleum production engineering used for well performance evaluation, nodal analysis, and forecasting.

## Features

- **Three IPR methods**
  - **Simple / Constant J** — single stabilized test point, linear IPR
  - **Vogel** — for saturated and undersaturated reservoirs (with bubble-point handling)
  - **Fetkovich** — multi-rate test regression (log-log plot with n, C coefficients)
- **Future IPR prediction** — project how the IPR curve shifts as reservoir pressure declines
- **Real field data demos**
  - A real published multi-rate test (Well B, Keokuk Pool, Oklahoma, 1935) — includes an actual repeat test 8 months later, used to validate the future-IPR prediction against real data
- **Custom data upload** — bring your own well test data (CSV/Excel)
- **AOF (Absolute Open Flow) reporting** — present and future, with % change
- **Downloadable results** — generated IPR curve values as CSV

