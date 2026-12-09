# UK Train Rides Analysis: Business Questions

This document lists the business questions answered by the Power BI dashboard built on the UK train rides dataset (~31.6K tickets). Each question is mapped to the DAX measure or model column that answers it.

## Data Model

Star schema with one fact table and six dimension tables, all related **one-to-many** with **single** cross-filter direction.

| Table | Type | Description |
|---|---|---|
| `Railway_Clean` | Fact | One row per ticket (`Transaction ID`) |
| `DimPayment` | Dimension | Payment method and purchase type |
| `DimTicket` | Dimension | Ticket class, ticket type, peak hour |
| `DimRoute` | Dimension | Departure station, arrival destination, route |
| `DimDelayReason` | Dimension | Reason for delay |
| `Dim Journey Date` | Dimension | Date of journey |
| `Dim Purchase Date` | Dimension | Date of purchase |

---

## 1. Revenue & Sales

| # | Question | Measure / Field |
|---|---|---|
| 1 | What is the total revenue and the total number of tickets sold? | `Total Revenue`, `Total Tickets` |
| 2 | What is the average ticket price? | `Average Ticket Price` |
| 3 | Which ticket class (Standard or First) generates more revenue? | `Total Revenue` by `DimTicket[Ticket Class]` |
| 4 | How much revenue does each ticket type (Advance, Anytime, Off-Peak) generate? | `Total Revenue` by `DimTicket[Ticket Type]` |
| 5 | Which month has the highest revenue? | `Total Revenue` by `Dim Journey Date[Month Name]` |

## 2. Routes & Demand

| # | Question | Measure / Field |
|---|---|---|
| 6 | What are the top 5 routes by revenue? | `Top 1 Route Revenue`, `Total Revenue` by `DimRoute[Route]` |
| 7 | What are the lowest-performing routes by revenue and sales? | `Total Revenue`, `Total Tickets` by `DimRoute[Route]` |
| 8 | Which arrival destination has the highest demand? | `Total Tickets` by `DimRoute[Arrival Destination]` |
| 9 | What are the busiest weekday and busiest month? | `Busiest Weekday`, `Busiest Month` |
| 10 | How many tickets are sold during peak hours? | `Peak Hour Tickets` |

## 3. Payment & Purchase Channels

| # | Question | Measure / Field |
|---|---|---|
| 11 | What is the most used payment method? | `Most Used Payment Method` |
| 12 | How much revenue comes from Contactless, Credit Card, and Debit Card, and what share is each? | `Contactless Revenue`, `Credit Card Revenue`, `Debit Card Revenue`, `Contactless Revenue %` |
| 13 | How does online revenue compare to station revenue? | `Online Revenue`, `Online Revenue %`, `Station Revenue`, `Station Revenue %` |
| 14 | Which purchase type generates the most revenue? | `Top Purchase Type Name` |

## 4. Customer Behavior & Booking Patterns

| # | Question | Measure / Field |
|---|---|---|
| 15 | What percentage of tickets are booked on the same day as travel? | `Same Day Bookings`, `Same Day Booking %` |
| 16 | How many days in advance do customers book long journeys (over 60 minutes)? | `Avg Advance Days Long Journeys` |
| 17 | What share of tickets are bought with a railcard? | `Railcard Tickets Share %` |
| 18 | Do railcard holders pay a lower average price? | `Avg Price with Railcard`, `Avg Price Without Railcard` |
| 19 | How much revenue comes from railcard vs non-railcard tickets? | `Revenue with Railcard`, `Revenue Without Railcard` |
| 20 | What is the share of each ticket type in total tickets? | `Advance Tickets %`, `Anytime Tickets %`, `Off-Peak Tickets %` |

## 5. Operational Performance & Delays

| # | Question | Measure / Field |
|---|---|---|
| 21 | What percentage of journeys are on time, delayed, or cancelled? | `On-Time Rate %`, `Delay Rate %`, `Cancelled Rate %` |
| 22 | What is the average delay duration for delayed trips? | `Avg Delay Minutes` |
| 23 | What is the total delay time across all journeys? | `Total Delay Minutes` |
| 24 | What is the most common reason for delay? | `Top Delay Reason` |
| 25 | How many delays are caused by signal failures? | `Signal Failure Delays` |
| 26 | Which routes suffer the most delays? | `Delay Rate %` by `DimRoute[Route]` |
| 27 | Do delays increase on specific weekdays or months? | `Delayed Trips` by `Dim Journey Date` |

## 6. Refunds & Financial Impact

| # | Question | Measure / Field |
|---|---|---|
| 28 | What share of tickets result in a refund request? | Refund measures on `Railway_Clean[Refund Request]` |
| 29 | Is there a relationship between delays and refund requests? | `Delayed Trips` vs refund requests |
| 30 | How much revenue is affected by delayed or refunded journeys? | `Total Revenue` filtered by journey status and refund request |

## 7. Trends Over Time

| # | Question | Measure / Field |
|---|---|---|
| 31 | How does revenue change from month to month? | `Total Revenue` by `Dim Journey Date[Month Name]` |
| 32 | How does the purchase month differ from the travel month? | `Dim Purchase Date` vs `Dim Journey Date` |

---

## Tools

- Power BI Desktop (Power Query, DAX, data modeling)
- Dataset: UK train rides (`TrainRidesCleaned.csv`)
