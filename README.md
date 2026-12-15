# Optimizing NBA Player Prop Parlays with Mixed-Integer Programming

**Team:** William Erne, Sam Bianco, Luke Autenrieb · Miami University MSBA
(ISA 634: Optimization)
**Tools:** Python, Gurobi, The Odds API, pandas, Google Colab

## Problem
Parlays (bets that combine several legs and pay out only if every leg wins) usually
favor the sportsbook. With a $100 bankroll, we built an optimization model that picks
which NBA player prop parlays to place, and how much to wager on each, to maximize
expected profit while following betting and risk rules:
- Spend at most $100 on one to three parlays, wagering $10–$25 on each
- At least 3 legs per parlay, no more than 2 from the same game, odds at or below +1000
- Never use the same player twice
- Keep the expected amount lost at or below $40

## Data
- **The Odds API:** live player prop odds (points, rebounds, assists, threes) from
  five sportsbooks for the December 8, 2026 NBA slate (Celtics @ Hawks, Spurs @ Grizzlies)

## Approach
1. **Fair probabilities:** removed the vig from Pinnacle's prices (falling back to an
   average of FanDuel, BetMGM, and BetRivers) to estimate each leg's true win probability
2. **Finding an edge:** compared fair probabilities to DraftKings prices. Only 13 of 200
   props had a positive expected value, and the largest edge was 6.6%.
3. **Preprocessing:** shortlisted 9 legs, generated all 246 two- to four-leg parlays,
   and filtered out those that broke the parlay rules, leaving 66 candidates
4. **MIP model in Gurobi:** 132 decision variables (integer wagers, binary picks) and
   145 constraints covering budget, wager limits, expected-loss risk, and player
   diversification
5. **Sensitivity analysis:** fixed the chosen parlays and solved the LP relaxation to
   get shadow prices and allowable ranges

## Results
- **Optimal plan:** two 3-leg parlays ($25 at +835 and $20 at +727), $45 wagered in total
- **Expected profit:** $3.24, a 7.2% expected return on the money wagered
- **What limits profit:** the $40 expected-loss cap (each extra $1 of allowed risk adds
  about $0.04) and the $25 wager cap on the best parlay (each extra $1 adds about $0.07).
  The $100 budget was never binding.

## Limitations & Extensions
Assumes legs are independent (same-game legs are correlated), relies on small edges
that are sensitive to probability estimates, and reflects a single point in time on a
two-game slate. Possible extensions: a Markowitz risk term, Kelly criterion sizing,
a CVaR constraint, or larger slates and other sports.

## Files
- `Preprocessing_Final_Project.ipynb`: odds collection, de-vigging, edge
  calculation, parlay generation, and filtering
- `Gurobi_Final_Project_ISA_634.ipynb`: MIP model, solution, and sensitivity analysis
- `ISA 634 Final Report.pdf`: full written report
