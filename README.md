# E-Commerce Simulation Workspace

An interactive, client-side financial modeling dashboard that lets users adjust real-time conversion, traffic allocation, and margin levers to forecast revenue growth and net profit lift for a tech hardware retail business.

## Live Demo

**[Open the E-Commerce Simulation Workspace](https://gemini.google.com/share/b09b9f1f7e98)**

## Overview

Built as a portfolio showcase bridging data analytics, UX, and product strategy, this workspace translates hardware e-commerce funnel metrics into real-time interactive forecasts. Users can test strategic levers and immediately see how changes affect monthly revenue, gross profit, and annual run-rate.

## Key Features

- **Interactive Strategy Levers:** Adjust mobile conversion lift, shift budget from paid social to high-intent search, and toggle accessory/warranty bundling and automated cart recovery flows.
- **Custom Gross Margin Control:** Accessible dark-tech glassmorphic `-` / `+` stepper buttons clamped between 10% and 80%, synchronized with live calculations and screen-reader announcements.
- **Real-Time KPI Strip:** Dynamic calculations for Monthly Revenue Lift, Gross Profit Gain, Annualized Run-Rate, Blended AOV, and projected monthly orders.
- **Data Visualization:** Baseline vs. simulated monthly revenue and profit bar chart powered by Chart.js.
- **Built-In Onboarding:** Collapsible **Purpose & Quick Start** guide banner that can be hidden or reopened anytime via the **How to Use** button.
- **Responsive Design:** Adapts cleanly across mobile, tablet, and desktop viewports with 44×44px minimum touch targets and `touch-action: pan-y` sliders.
- **WCAG 2.1 AA Accessibility:** High-contrast focus states, semantic controls, keyboard navigation, ARIA roles/switches, and `aria-live` announcements.
- **Utility Actions:** One-click **Copy Snapshot** (with non-blocking toast feedback) and **Reset Defaults**.

## Tech Stack

HTML5, Tailwind CSS, JavaScript, Chart.js, Responsive Design, WCAG 2.1 AA Accessibility

## Getting Started Locally

No build step or backend server is required:

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (internet access is required to load Tailwind CSS and Chart.js from their public CDNs).

## How to Use

1. **Set Gross Margin %** using the `-` / `+` stepper buttons or numeric input in the header.
2. **Drag the sliders** to model Mobile Conversion Lift and Paid Social → High-Intent Search budget reallocation.
3. **Toggle the switches** to test Accessory & Warranty Bundling and Automated Cart Recovery.
4. **Review the KPI cards and chart** to compare simulated performance against the baseline (`140,000` monthly sessions, `2.4%` CVR, `$240` AOV).
5. Use **Copy Snapshot** to copy a summary of the current scenario, or **Reset Defaults** to start over.

## Privacy & Security

This application runs purely client-side with zero backend dependencies, no tracking scripts, and no personally identifiable information (PII). All baseline figures are synthetic model inputs.
