# Florida Seller Net Sheet Calculator

A comprehensive, client-side web application for calculating estimated net proceeds from Florida real estate sales. This calculator provides accurate estimates for Florida-specific closing costs, commissions, taxes, and prorations, with scenario-based projections (conservative, most likely, optimistic).

## Features

- **Comprehensive Input Form**: Capture all key details including sale price, commissions, mortgage payoffs, property taxes, HOA fees, and more
- **Florida-Specific Calculations**: 
  - Documentary stamp tax (0.70% of sale price)
  - Tiered title insurance rates (FL promulgated rates)
  - Property tax proration (paid in arrears)
  - HOA/condo fee proration
  - Estoppel fees (default $250)
- **Scenario Analysis**: Three projection scenarios (Low/Conservative, Mid/Most Likely, High/Optimistic) with adjustable multipliers
- **Detailed Results Table**: Organized breakdown of all costs, payoffs, prorations, and credits
- **Interactive Bar Chart**: Visual representation of cost breakdown using Chart.js
- **Mobile-Responsive Design**: Clean, professional interface that works on all devices
- **Print-Friendly**: Optimized for printing and PDF export
- **Input Validation**: Real-time validation with error messages
- **Pure Client-Side**: No server required, works entirely in the browser

## Technologies Used

- **HTML5**: Semantic markup and form structure
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **Vanilla JavaScript**: DOM manipulation, calculations, and Chart.js integration
- **Chart.js**: Interactive bar charts for cost visualization

## Installation

No installation required. Simply download the `index.html` file and open it in any modern web browser.

### For Development

1. Clone or download the repository
2. Open `index.html` in your preferred browser
3. The application runs entirely client-side with no dependencies to install

## Usage

1. **Enter Property Details**: Fill in the sale price (required) and other property information
2. **Configure Closing Details**: Set commission rates, mortgage balances, taxes, and fees
3. **Generate Net Sheet**: Click the "Generate Net Sheet" button to calculate results
4. **Review Scenarios**: Switch between Low, Mid, and High scenarios using the tabs
5. **Export Results**: Use the Print button for PDF export or Email button to share estimates

### Key Calculations

- **Documentary Stamp Tax**: $0.70 per $100 of sale price (FL state rate)
- **Title Insurance**: Tiered rates based on sale price (Owner's Policy)
- **Tax Proration**: Seller pays taxes from January 1 to closing date
- **HOA Proration**: Seller pays fees for days owned in closing month
- **Commission**: Total commission split between listing and selling brokers

## Screenshots

### Input Form
Professional form interface with organized sections for property details, commissions, payoffs, and fees.

### Results Display
Detailed table showing complete cost breakdown with summary cards and interactive chart.

### Mobile View
Responsive design optimized for mobile devices with touch-friendly controls.

## Demo

[View Live Demo](https://vachavez87.github.io/florida-seller-net-sheet-calc-demo/)

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

## Acknowledgments

- Florida Department of Revenue for tax rate information
- Title insurance industry standards for promulgated rates
- Chart.js library for charting capabilities</content>