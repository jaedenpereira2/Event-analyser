#  AI-Powered College Event Analyzer

An interactive web application that transforms **student feedback** into actionable insights using **sentiment analysis, NPS (Net Promoter Score), and keyword extraction**.  
Built for analyzing event feedback in a simple, intuitive, and visually appealing way.

---

##  Features

-  **Upload Feedback Data** – Supports CSV and Excel files (`.csv`, `.xlsx`, `.xls`).
-  **Text Input Mode** – Enter feedback directly, one response per line.
-  **Automatic Analysis**:
  - Sentiment classification (Positive, Neutral, Negative)
  - NPS categorization (Promoters, Passives, Detractors)
  - Keyword frequency extraction
-  **Dashboard**:
  - Sentiment distribution (pie chart)
  - NPS score and distribution (bar chart)
  - Top keywords list
-  **Detailed Analytics**:
  - Individual response-level analysis
  - Summary of overall feedback trends
-  **Export Options**:
  - Download analysis summary (TXT)
  - Export detailed results (CSV)
  - Save charts & visualizations (PNG)

---

##  Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Data Visualization**: [Chart.js](https://www.chartjs.org/)
- **File Handling**: [SheetJS (xlsx)](https://sheetjs.com/) for Excel/CSV parsing
- **Design System**: Custom responsive styles with light/dark mode support

---

##  Project Structure
├── index.html # Main UI and structure
├── style.css # Styling and responsive design
├── app.js # Core logic: file handling, sentiment analysis, NPS, charts

---

##  How to Use

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/college-event-analyzer.git
   cd college-event-analyzer
2. Open the Application
    Simply open index.html in your browser.
    No backend required – everything runs client-side.

3. Upload or Enter Feedback
    Upload a .csv or .xlsx file containing feedback.
        Expected column names: feedback, response, comment, or text.
    OR enter responses manually in the text input (one per line).

4. Analyze
    Click Analyze Feedback to process responses.
    View results on the Dashboard and Analytics tabs.

5. Export Results
    Go to the Export tab to download summaries, CSVs, or charts.

---

##  Example Use Case
    After a college event, collect survey responses.
    Upload responses to the analyzer.
    Instantly view:
        Percentage of positive vs negative feedback
        Overall NPS score (event satisfaction)
        Top recurring keywords (e.g., “speakers”, “food”, “organization”)