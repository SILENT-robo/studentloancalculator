# Student Loan Strategizer

A comprehensive student loan calculator designed for engineering and MBA students to strategize their repayment, visualize interest accrual during moratorium, and compare repayment options.

## Features

- **Moratorium Period Logic**: Calculates interest accumulation during study + grace period.
- **Immediate Repayment Mode**: Compare savings by skipping the moratorium (Option C).
- **Invest vs. Prepay Analyzer**: Decision tool to choose between prepaying loan or investing surplus cash.
- **Disbursement Schedule**: Handle tranche-based loan disbursements.
- **Tax Benefits**: Estimates Section 80E tax savings based on tax brackets.
- **Visualizations**: Interactive charts for cost breakdown and Debt-to-Income (DTI) ratio.
- **PDF & CSV Export**: Download schedules for offline analysis.

## Tech Stack

- **Frontend**: HTML5, Vanilla JavaScript
- **Styling**: Tailwind CSS (via CDN)
- **Charts**: Chart.js (via CDN)
- **Fonts**: Google Fonts (Inter)

## Deployment

This project is a static website and can be hosted on:
- **AWS Amplify**
- GitHub Pages
- Vercel / Netlify

### AWS Amplify Setup
1. Push this code to a GitHub repository.
2. Go to AWS Amplify Console -> "Host web app".
3. Select GitHub and choose this repository.
4. Accept default build settings (it detects static assets automatically).
5. Click "Save and Deploy".
