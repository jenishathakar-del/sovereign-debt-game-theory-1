# sovereign-debt-game-theory-1
# Structural Austerity vs. Rational Default: A Nash Equilibrium Analysis of Sovereign Debt Distress

## Project Introduction & Intent
As a high school student observing the complex dynamics of international trade and sovereign finance, I wanted to investigate how distressed nations make strategic decisions under severe credit strains. Traditional introductory models often frame debt crises through rigid parameters. However, during real-world crises—such as the Eurozone structural adjustments or emerging market liquidity constraints—debtor states face a difficult balance between severe domestic austerity and the long-term penalties of default.

I engineered this Python game-theoretic simulation framework to move past simplified static grids and map interactive strategic utilities. The system establishes distinct institutional entities representing a distressed debtor state and an international creditor coalition. By evaluating how changing default penalties shift the rational choices of both actors, this project explores the boundaries where theoretical strategic equilibrium interacts with real-world macroeconomic stability.

## Theoretical Framework: Fiscal Drag vs. Reputational Capital
This research re-evaluates sovereign debt distress through the lens of strategic constraints rather than basic binary choices. The framework focuses on the friction between **structural fiscal austerity** and **long-term capital exclusion costs**. When an international lending coalition requires severe fiscal consolidation as a condition for emergency funding, it introduces an austerity multiplier that can trigger domestic economic contraction.

The debtor nation must balance this internal economic downturn against the external costs of a rational default—including capital market exclusion, potential trade disruptions, and reputational loss. Conversely, the creditor faces a choice between extending a structural bailout or enforcing strict compliance, balancing immediate capital recovery against broader systemic contagion risks. The model maps these moving payoffs to identify the points where default transitions from an extreme crisis to a mathematically predictable strategy.

## Quantitative Architecture & Strategic Logic
The simulation engine utilizes an Object-Oriented Programming (OOP) design pattern built across stateful `SovereignNation` and `CreditCoalition` classes. The framework calculates non-linear utility functions to evaluate strategic outcomes. The debtor utility ($U_{\text{debtor}}$) tracks the economic drag of repayment vs. the structural penalty ($P_{\text{exclusion}}$) and reputational cost ($C_{\text{reputation}}$) of default:

$$U_{\text{debtor}}(\text{Repay}) = -(\text{Debt Stock} \times (1 + \alpha_{\text{drag}}))$$
$$U_{\text{debtor}}(\text{Default}) = -(P_{\text{exclusion}} + C_{\text{reputation}})$$

The creditor utility ($U_{\text{creditor}}$) balances capital exposure against containment costs and systemic cross-border contagion shocks ($\Omega_{\text{contagion}}$):

$$U_{\text{creditor}}(\text{Default}, \text{Bailout}) = -(E_{\text{exposure}} \times 0.3) - \Omega_{\text{contagion}}$$

The framework sweeps across a gradient of institutional penalties to isolate the dynamic **Nash Equilibrium**—the strategic intersection where neither player can unilaterally alter their choice to achieve a better macroeconomic outcome.

![Sovereign Debt Strategic Simulation Analysis](sovereign_debt_game_theory_matrix.png)

## Empirical Simulation Results & Analysis
Running the game-theoretic processing engine reveals critical insights into structural default dynamics:

* **The Equilibrium Shift Boundary:** The simulation maps a clear crossover point. When the external market exclusion penalties fall below the internal economic drag caused by ongoing austerity mandates, the dominant strategy for the sovereign state shifts rationally from repayment to default.
* **The Austerity Paradox:** Creditor payoff tracks show that enforcing strict austerity can inadvertently trigger the exact default behavior it aims to prevent. As the internal domestic drag weakens the debtor state's economic base, the nation is pushed across the strategic boundary, creating systemic write-downs for the creditor coalition.

## Conclusion & Undergraduate Research Takeaways
Building this strategic game framework demonstrated that managing sovereign debt vulnerabilities requires moving beyond rigid, one-size-fits-all assumptions. By engineering a functional simulation model that balances internal fiscal multipliers against external institutional penalties, this portfolio project allowed me to develop tangible skills in game-theoretic modeling, interactive utility optimization, and international political economy, providing a rigorous foundation for future undergraduate research.
