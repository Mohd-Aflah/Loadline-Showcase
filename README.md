<div align="center">
  <img src="loadline.svg" alt="Loadline logo" width="96" />

# Loadline

**Tomorrow's electricity demand in Great Britain, forecast every morning by a system that looks after its own model.**

### [loadline.aflah.xyz](https://loadline.aflah.xyz)

No account needed. Works on desktop and phone, in light and dark.

For people who want to see a complete machine-learning system in daily use, and for students of forecasting.

This repository is a showcase. The source code is private.

</div>

---

![The forecast for a day with what happened](screenshots/forecast.png)

Loadline is a complete MLOps platform on real, open data. Every morning it collects electricity demand and weather forecasts, forecasts the next day for each half hour, scores the days that have finished, and checks whether its model is getting worse. When needed, it trains a new model and tests it beside the live one before letting it take over. Nobody presses a button.

## What you can do

### Check the track record
Every finished day is compared with what happened, with the grid operator's own forecast, and with simply repeating the week before. The worst days are listed too.

![Errors of Loadline, the grid operator and last week](screenshots/record.png)

### Change the weather
Make tomorrow colder, duller or windier. The live model runs again in your browser and shows the new demand.

![A cold spell raises demand](screenshots/whatif.png)

### See the life of every model
Which model is live, which one is on trial, and why each earlier one was promoted or rejected.

![The model registry](screenshots/models.png)

### Watch for drift
Eight checks each morning: the error, leaning to one side, the expected range, the weather and demand itself.

![This morning's drift checks](screenshots/drift.png)

### Use the API
Forecasts, accuracy, scenarios, models and health as JSON, without a key.

## How it works

![Open data goes through the daily run into files in git, and from there to the website and the API](architecture.svg)

## Results

Average error as a share of demand, over 358 days of 2026.

| Forecast, made the morning before | Error | 95% range |
| --- | --- | --- |
| Same time last week | 8.28% | 7.47 to 9.21 |
| **Loadline** | **3.21%** | 2.99 to 3.42 |
| Grid operator | 3.00% | 2.76 to 3.25 |

The operator is still slightly better: Loadline was closer on 161 of the 358 days.

**What to know about these numbers.** The system went live on 30 December 2026. The days before were replayed by the same code, each with only the data of that morning. The model's recipe was chosen on 2025. Live results are added every day on the [Track record](https://loadline.aflah.xyz/record).

## Training and automation

- **The model** averages 48 linear models with 1,200 boosted trees over 56 signals: recent demand, this morning's demand, weather, hidden solar and wind power, and the calendar.
- **Training** starts every four weeks, or earlier when the error is on alert.
- **Trials** run for 14 days beside the live model. In the replay of 2026, six of 13 new models went live and seven were rejected.
- **The registry** keeps every version with its data, reason, commit and result. One click puts the model before back.
- **A release check** compares the model on the website with the one in Python. If they differ by more than 1 MW, nothing is published.
- **A test against looking ahead** changes all later data and checks that no input of the forecast moves.

## Documentation

Read the [research paper](https://loadline.aflah.xyz/docs/paper): question, method, data, results, failures and references.

The full documentation is on the website: [overview](https://loadline.aflah.xyz/docs/overview), [architecture](https://loadline.aflah.xyz/docs/architecture), [data](https://loadline.aflah.xyz/docs/data), [the model](https://loadline.aflah.xyz/docs/model), [evaluation](https://loadline.aflah.xyz/docs/evaluation), [life cycle and drift](https://loadline.aflah.xyz/docs/lifecycle), [API](https://loadline.aflah.xyz/docs/api), [operations](https://loadline.aflah.xyz/docs/operations) and [limits and licences](https://loadline.aflah.xyz/docs/limits).

<div align="center">
  <img src="screenshots/phone.png" alt="Loadline on a phone" width="280" />
</div>

## Built with

Python, LightGBM and NumPy for the data and the model. TypeScript, React and Vite for the website. Cloudflare Pages for the website and the API. GitHub Actions for the daily run, training and checks.

Supported by National Energy SO Open Data, under the [NESO Open Data Licence](https://www.neso.energy/data-portal/ngeso-open-licence). Weather data by [Open-Meteo.com](https://open-meteo.com/), under CC BY 4.0, averaged over eight cities. Loadline is not connected to the National Energy System Operator, and it is not for running a power system.

---

<div align="center">

**[loadline.aflah.xyz](https://loadline.aflah.xyz)**

Developed by [Mohd-Aflah](https://aflah.xyz). Contact: [support@aflah.xyz](mailto:support@aflah.xyz)

The source code is private. This repository is a public showcase of the project.

© 2026 Mohammed Aflah. All rights reserved.

</div>
