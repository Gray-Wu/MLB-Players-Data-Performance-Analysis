# MLB-Players-Data-Performance-Analysis

## Overview
This project investigates whether a pitcher's college and minor league 
track record can predict how likely they are to get injured once they 
reach the MLB. Teams, scouts, and front offices spend millions on draft 
picks with no reliable way to assess long-term injury risk before a player 
even throws their first MLB pitch. This project aims to build that model.

## Question
Can a pitcher's college and minor league track record predict how likely 
they are to get injured once they reach the majors?

## Data Sources
- **Lahman Database** (SABR) — Player bios, career pitching stats, 
  CollegePlaying table linking players to colleges, Drafts table
- **Baseball Savant / Statcast** (MLB) — Pitch-level data including 
  velocity, spin rate, movement, and arm angle
- **FanGraphs** — Advanced pitcher metrics per season (FIP, xFIP, K/BB, 
  Stuff+, WAR)
- **ProSportsTransactions** — IL placement and activation logs with injury 
  descriptions
- **The Baseball Cube** — College pitcher season statistics including IP, 
  ERA, K, and BB

## Models
The project uses three distinct modeling approaches:

### 1. Multiple Linear Regression (MLR)
Predicts how many innings a pitcher will throw until their first injury 
using a base model with no outlier removal or variable selection.

### 2. Logistic Regression
Predicts whether or not a pitcher will be injured in a given season 
(`injured_this_year`: 1 = injured, 0 = not injured) using college 
workload and MLB statistics as predictors. Implemented in R using the 
`glm()` function with a binomial family.

### 3. Elastic Net
Variable selection method combining LASSO and Ridge regression to build 
a simpler, more interpretable model. Implemented in Python using 
scikit-learn's ElasticNet class.
