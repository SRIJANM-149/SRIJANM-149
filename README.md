<p align="center">
  <a href="https://srijanm-149.github.io/"><img src="hero.svg" alt="Srijan Mishra. Quant Engineer at Noether Meridian. Quant research and football analytics." width="100%"/></a>
</p>

<p align="center">
  <a href="https://srijanm-149.github.io/"><img src="https://img.shields.io/badge/portfolio-srijanm--149.github.io-111111?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/srijanmishra2006/"><img src="https://img.shields.io/badge/LinkedIn-srijanmishra2006-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:srijanmishra070306@gmail.com"><img src="https://img.shields.io/badge/email-say%20hi-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://orcid.org/0009-0008-2937-7115"><img src="https://img.shields.io/badge/ORCID-0009--0008--2937--7115-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://leetcode.com/u/Srijan_Q/"><img src="https://img.shields.io/badge/LeetCode-Srijan__Q-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

<p align="center"><img src="terminal.svg" alt="Terminal summary of my work" width="100%"/></p>

> **A backtest is guilty until proven innocent.** I'm a maths student at SVNIT Surat and a Quant Engineer at [Noether Meridian](https://noethermeridian.com/). Most of my job is asking "are we sure?": is the pricing code right, does the result survive all the ideas that didn't work, can someone else rerun it and get the same numbers?

## ζ What I'm building

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>ζ Zeta <sub><i>release candidate 2</i></sub></h3>
      <a href="https://noethermeridian.com/">Noether Meridian</a>'s liquidity decision engine and terminal. A treasury or portfolio team gives it positions, payments due on fixed dates and the sales it could make through dealers. Zeta finds which sales to make, and when, so every payment is funded at the lowest worst-case cost.
      <br/><br/>
      I built RC2 end to end. All the financial logic is <b>C++20</b>, a <b>Rust</b> layer starts and supervises the engine, and a browser UI sits on top. Cash floors, protected holdings and dealer capacity are hard constraints: if no plan meets them, Zeta says so and releases nothing. It ships with a build and acceptance pipeline and dated verification evidence.
      <br/><sub><i>Research software. Not in production, not live-traded, not calibrated to live markets.</i></sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/-C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20"/>
      <img src="https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 <a href="https://github.com/Alpha-Stochastic-Research/asr-quant">ASRQuant 1.3.0</a></h3>
      Open-source Python library for quant research: 84 modules, 258 public callables. I led its independent validation as 33 tracked work packages: put–call parity, implied-vol round trips, curve repricing, hazard-curve bootstrap, PSD covariance checks, and a review of CPCV, PBO, White's Reality Check and SPA.
      <br/><br/><b>336 tests passing</b> at release.
      <br/><br/>
      <a href="https://pypi.org/project/asrquant/"><img src="https://img.shields.io/pypi/v/asrquant?style=flat-square&label=PyPI&color=3775A9" alt="PyPI"/></a>
    </td>
    <td width="50%" valign="top">
      <h3>⚽ PremierLock</h3>
      A Premier League prediction engine, judged honestly against the betting market.
      <ul>
        <li>Dixon–Coles-style blend closes <b>89%</b> of the gap to closing lines</li>
        <li>xG/xPts regression flags: <b>29%</b> lower points-forecast error</li>
        <li>Player projections: <b>9.8%</b> lower error than form</li>
        <li>FPL MILP: <b>+10.6</b> points per gameweek over form picks</li>
      </ul>
      Plus a Monte Carlo season simulator and transfer valuation.
    </td>
  </tr>
</table>

<p align="center"><img src="pitch.svg" alt="Five different goals, one after another: a counter-attack, a cross and header, a long shot, a cutback and a penalty, each with its expected goals" width="100%"/></p>
<p align="center"><img src="goalmouth.svg" alt="The goal from the front, showing where each of the five goals went in, sized by expected goals" width="100%"/></p>

## 📄 Papers

- **A Pre-Registered Protocol for Testing a Local Intraday Regime-Break Candidate in the S&P/TSX Composite**<br/>
  A. K. Touré, **S. Mishra**, D. Shah · *Preprint, Sep 2026* · [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.22706824-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.22706824)<br/>
  <sub>Search a day of prices for the best-looking break and you'll always find one. Selection-aware inference, component-specific bootstrap nulls, Romano–Wolf / max-T control. Monte Carlo familywise size: 3.98% at a 5% target.</sub>
- **Quantitative Research Under Real-World Constraints**<br/>
  A. K. Touré, **S. Mishra** · *Release paper for ASRQuant 1.3.0, Sep 2026* · [PDF](https://github.com/Alpha-Stochastic-Research/asr-quant/blob/main/paper/ASRQuant_paper.pdf)

## 🧪 Also on the bench

| | |
|---|---|
| 🎲 [**Scenarizon**](https://github.com/SRIJANM-149/Scenarizon) | Drops a trading strategy, in any language, into 30 hidden markets: no network, no tickers known in advance. Catches look-ahead by deleting the future and checking whether the past changes. Built for the quant track of Genesis 2.0 at SVNIT. |
| 📐 **GammaDesk** · *planning* | Dealer gamma and delta exposure from CBOE option chains, the gamma flip, and a pre-registered block-bootstrap test of whether the gamma regime predicts the next session. Designed, not built. No results yet. |
| 🏦 [**Efficiency–Equity Nexus**](https://github.com/SRIJANM-149/Efficieny-Equity-Nexus) | DEA (CCR and BCC) plus momentum ranking of India's 20 largest banks, in R. |
| 📉 [**Mean–variance instability**](https://github.com/SRIJANM-149/Estimation-Instability-in-Unconstrained-Mean-Variance-Optimization) | Nifty 50 Markowitz weights over two windows. Same stocks, same maths, very different weights. |
| 📝 [**Expository-Study**](https://github.com/SRIJANM-149/Expository-Study) | LaTeX notes on the maths I'm reading. |
| 📚 [**Learning-R**](https://github.com/SRIJANM-149/Learning-R) | My reading list for R: free books, tutorials and lectures sorted by topic, with a study path and every link checked. |

## 🧠 Currently learning

**Statistical learning** at the level of ESL and ISL, and **computer vision**, so I can track players and the ball from match video.

## 🎓 Training

- **Summer School on Mathematical Finance**, IISER Pune (May–Jul 2026), with Dr. Anindya Goswami. Commended for *"critical investigation of optimal portfolio solutions"*.
- **Finance & Quantitative Modeling for Analysts**, UPenn on Coursera.

## 🛠️ Tech stack

<p align="center">
  <img src="stack-languages.svg" alt="Languages: Python, C++, Rust, R" width="49%"/>
  <img src="stack-scientific.svg" alt="Scientific Python: NumPy, pandas, SciPy" width="49%"/>
  <img src="stack-modelling.svg" alt="Modelling: scikit-learn, XGBoost, PuLP" width="49%"/>
  <img src="stack-tools.svg" alt="Development: Git, Linux, VS Code, LaTeX" width="49%"/>
</p>
<p align="center"><sub>stochastic processes · derivative pricing · yield curves &amp; credit · portfolio optimisation · bootstrap &amp; multiple testing · structural breaks · Monte Carlo · LP/MILP</sub></p>

## 📊 Stats

<p align="center">
  <img src="stats.svg" alt="GitHub stats" height="190"/>
  <img src="langs.svg" alt="Most used languages" height="190"/>
</p>
<p align="center">
  <img src="activity.svg" alt="Commit activity" height="115"/>
</p>

<p align="center">
  <i>"Talent is something you make bloom, instinct is something you polish."</i><br/>
  <sub>Ego Jinpachi, Blue Lock</sub>
</p>
