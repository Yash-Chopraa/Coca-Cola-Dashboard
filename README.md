# Coca-Cola-Dashboard

1. Project Title / Headline🥤 Coca-Cola Sales & Profitability Insights Dashboard

An interactive Power BI sales analytics and AI-driven profitability dashboard designed to track beverage brand performance, regional sales across the United States, and key drivers behind operating profit.   

2. Short Description / PurposeThe Coca-Cola Sales Dashboard is an interactive Power BI report built to monitor and analyze $8.22M in total sales and 16.48M units sold across six core beverage brands throughout 2022. By combining regional mapping, brand-level financial breakdowns, and AI-powered Key Influencers and Q&A visuals, this dashboard helps sales managers, regional directors, and financial analysts identify top-performing products, uncover what drives operating profit increases, and explore data using natural language.   

3. Tech StackThe dashboard was built using the following tools and technologies:📊 Power BI Desktop – Main business intelligence and data visualization platform used to design the report layout, custom red-and-white brand theme, and interactive visuals.   
📂 Power Query – Data ingestion, cleaning, and transformation layer used to structure invoice dates, regional fields, and financial metrics.   
🧠 DAX & Built-in AI Visuals – Used for calculating operating margins, average unit prices, and powering the AI Key Influencers and Q&A natural language components.   
🗺️ TopoJSON Shape Map (usa.states.topo.json) – Custom geographic mapping resource used to render state-level sales and unit volume distributions across the US.   📁 File Format – .pbix for the interactive Power BI report and data model, and .png for static dashboard previews.   

4. Data SourceSource: Coca-Cola US Retail Sales Dataset (2022 Invoice Transactions).Structure: Transactional sales records spanning from January 2, 2022, to December 25, 2022, tracking Beverage Brand (Coca-Cola, Dasani Water, Diet Coke, Sprite, Powerade, and Fanta), Invoice Date, US State / Region, Units Sold, Price per Unit, Total Sales, Operating Profit, and Operating Margin.

5. Features / HighlightsBusiness Problem
Managing a multi-brand beverage portfolio across dozens of US states generates massive transactional data, making it difficult for stakeholders to quickly pinpoint which products drive the highest margins versus high unit volume, or which states underperform. Decision-makers need an intuitive way to answer ad-hoc questions and identify statistical drivers behind operating profit without digging through raw spreadsheets.Goal of the Dashboard

- To deliver a centralized, self-service analytics tool that:Tracks total revenue ($8,215,165), unit volume (16,482,500), and operating profit ($3,041,142) across all beverage lines.
Uses AI diagnostics to isolate the exact product factors that increase operating profit.
Visualizes geographic sales performance across US states.
Empowers non-technical users to query the dataset directly via natural language prompts.

- Walkthrough of Key VisualsInvoice Date Range Slicer (Top Right): 
An interactive timeline slider filtering all dashboard metrics between 02-01-2022 and 25-12-2022.

Natural Language Q&A Panel (Top Left): An interactive AI search box with pre-built starter prompts ("count regions", "most recent data", "average unit sold", "sort data by city") allowing users to type custom questions and generate instant visuals.

Brand Performance Matrix Table (Top Right): A comprehensive breakdown of all six beverage brands featuring conditional data bars for Total Sales (led by Coca-Cola at $1,923,053 and Dasani Water at $1,639,063), alongside Units Sold, Avg Price per Unit ($0.48 overall), Operating Profit, and Avg Operating Margin (37% overall).

Operating Profit Analysis with Key Influencers (Bottom Left): An AI-driven visual analyzing what causes Operating Profit to increase—revealing that when the brand is Coca-Cola, average operating profit increases by 501.3, and when it is Dasani Water, it increases by 214.9 (well above the overall average of 728.73).

Sales by US States Shape Map (Bottom Right): A choropleth map of the United States visualizing the sum of total sales and units sold by state, highlighting strong coastal and southern markets such as California, Texas, Florida, and New York.

- Business Impact & Insights
Portfolio Prioritization: Coca-Cola and Dasani Water together account for over 43% of total sales and serve as the primary statistical drivers of operating profit growth.
Pricing & Margin Optimization: While Dasani Water ($0.55/unit) and Powerade ($0.54/unit) command the highest average unit prices, core Coca-Cola achieves the highest operating margin (39%), guiding promotional and pricing strategies.
Regional Targeting: State-level mapping helps regional sales teams identify high-volume territories versus untapped states for targeted distribution campaigns.Self-Service Analytics: The embedded Q&A visual reduces reliance on data analysts for routine ad-hoc queries during executive reviews.

6. Screenshots / Demos: https://github.com/Yash-Chopraa/Coca-Cola-Dashboard/blob/main/Coca%20Cola%20Dashboard.png
