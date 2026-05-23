# RCA AI — SRE Incident Root Cause Analyzer

RCA AI is a high-fidelity, interactive **SRE (Site Reliability Engineer) monitoring and incident root cause analysis dashboard**. It simulates live server telemetry, automates diagnostic investigations, maps multi-phase log correlations, and suggests actionable immediate/long-term fixes.

## Key Features

1. **Simulated Incident Timers**: Progressive diagnostic pipeline from P1 outage detection to data gathering, AI metric analysis, and final structured reporting.
2. **Interactive Remediations**: Suggested fix panel equipped with an interactive **"Restart Service"** controller. Restarts restore metrics curves, clear alert indicators, and resolve stats dynamically.
3. **Telemetry Curves (Recharts)**: Three side-by-side time-series charts mapping HTTP Error Rates, Active Database Connection Pools (with red threshold lines), and Latency P99 response times.
4. **Greppable Log Viewers**: Styled terminal emulator showing 20 colored fake logs (INFO/WARN/ERROR) with search query filters, log matching counts, and root-cause row indicators.
5. **Alert timelines**: Vertical timeline tracking 8 correlated SRE alerts that transition dynamically from firing to resolved.
6. **jsPDF Diagnostic Exports**: Generates and downloads a polished, branded A4 incident summary PDF, containing timeline evidence logs and remedy configurations.

---

## Technology Stack

* **Framework**: React (React v19)
* **Build System**: Vite (Vite v8 with fast production compiling)
* **Styling**: Vanilla CSS (Variables, responsive grids, and CSS loading keyframes)
* **Icons**: Lucide React
* **Charts**: Recharts (Custom dark gradients and area graphs)
* **PDF Exporter**: jsPDF

---

## Getting Started

### Prerequisites

* Node.js (v18+)
* npm (v9+)

### Installation

1. Navigate to the project folder:
   ```bash
   cd rca-ai
   ```

2. Verify or install all package dependencies:
   ```bash
   npm install
   ```

### Running Locally

To launch the local development server:
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

### Building for Production

To compile a minified production bundle in the `dist/` directory:
```bash
npm run build
```
The build process compiles cleanly with 0 warnings or errors in approximately 1 second.
