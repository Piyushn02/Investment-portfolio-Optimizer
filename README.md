# Investment Portfolio Optimizer

This project is a investment analysis tool that evaluates and optimizes portfolios using Systematic Investment Plans (SIP) and historical market data. It helps identify the best fund allocation by balancing returns and risk based on past performance.

## Objective
The objective of this project is to determine the best allocation of funds for a SIP portfolio using historical data. The model evaluates portfolio performance and outputs an optimized fund combination that represents the most efficient balance between returns and risk.

## What Users Can Do
Using this project, users can:
- Evaluate the historical performance of their own investment portfolios
- Compare their current fund allocation with the optimized allocation
- Understand how asset weights affect long-term SIP returns
- Analyze the impact of diversification on portfolio stability
- Experiment with different funds and allocation constraints

## Project Description
The model uses historical adjusted close prices to simulate monthly SIP investments across multiple funds. Portfolio optimization is performed using risk-adjusted metrics, and results are presented through SIP growth visualizations and final portfolio values.

## Example Funds Used
EUNL.DE, EUNM.DE, EXS1.DE, SXR8.DE, GLD

## results
<img width="1740" height="870" alt="image" src="https://github.com/user-attachments/assets/393a71b5-60db-40c2-9d06-0cfa89212514" />
MODEL SIP - XIRR: 13.54 %

USER SIP XIRR: 10.83 %

Final SIP Value: assumption sip of 1000 euros from 01-02-2011 till date. 

User SIP: 427,421.24

Model SIP: 538,369.14

<img width="2121" height="1036" alt="image" src="https://github.com/user-attachments/assets/04975f1f-9df0-4dea-a485-63e9c390fedc" />

Final SIP Value (As of today): if invested in the single fund for the same time period 1000 euros from 01-02-2011. 

EUNL.DE: Final Value = 491,975, Invested = 179,000, XIRR = 12.51%

EUNM.DE: Final Value = 314,232, Invested = 179,000, XIRR = 7.15%

EXS1.DE: Final Value = 381,787, Invested = 179,000, XIRR = 9.51%

GLD: Final Value = 513,283, Invested = 179,000, XIRR = 13.01%

SXR8.DE: Final Value = 605,033, Invested = 179,000, XIRR = 14.92%

Optimized Portfolio:

Model Portfolio SIP: 538,369.14  return- 13.54%
