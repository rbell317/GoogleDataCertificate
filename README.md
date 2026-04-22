# Executive Summary

This case study examined customer churn using the IBM Telco Customer Churn dataset as a proxy for a subscription SaaS business. While the source industry is telecommunications, the underlying commercial model is highly relevant to SaaS because it includes recurring billing, contract choices, customer tenure, pricing tiers, add-on service adoption, payment behaviour, customer lifetime value, and clear churn outcomes. The project followed Google’s six-phase data analysis framework: Ask, Prepare, Process, Analyse, Share, and Act. The objective throughout was to identify the primary drivers of churn and determine where the business has the strongest opportunities to improve retention, protect recurring revenue, and improve long-term growth efficiency.

The dataset contained 7,043 customer records. Analysis showed that 1,869 customers churned during the measured period, producing an overall churn rate of **26.5%**. For any recurring revenue business, losing more than one in four customers represents a material commercial issue. It increases pressure on new customer acquisition, reduces customer lifetime value, weakens forecasting accuracy, and limits resources available for future product or service investment. 

A key finding was that churn was **not random or evenly distributed** across the customer base. Instead, it was concentrated in specific high-risk segments that can be identified and targeted. The most severe churn appeared among customers in their first six months, where churn reached **52.9%**, compared with **14.0%** for customers with 24+ months tenure. This strongly suggests that onboarding, early activation, expectation-setting, or first-use experience are major retention pressure points. In practical terms, many customers may be leaving before acquisition costs are recovered or long-term value is realised. 

Contract structure was another major driver. Customers on month-to-month plans churned at **42.7%**, compared with **11.3%** on one-year contracts and only **2.8%** on two-year contracts. This was one of the clearest patterns in the dataset and indicates that commitment level has a strong relationship with retention. For SaaS businesses, this supports strategies such as annual-plan migration, pricing incentives, bundled value propositions, or flexible commitment models that increase retention without creating unnecessary friction. 

Pricing and customer value also mattered. Customers in the high monthly charge band churned at **35.5%**, versus **10.9%** in the low charge band. This suggests that premium-paying customers may not be receiving sufficient perceived value, service quality, or differentiation relative to price paid. Although higher-value customers churned less overall than standard customers (**22.4% vs 30.6%**), each lost premium customer carries greater revenue impact. Protecting valuable accounts should therefore be a commercial priority. 

Operational factors were also significant. Customers paying by electronic check churned at **45.3%**, materially above automatic payment methods, which were below **17%**. This implies that billing friction, lower commitment behaviour, or recurring cancellation moments may contribute to avoidable churn. Separately, customers without Online Security or Tech Support churned at around **42%**, compared with approximately **15% to 20%** for customers who had these services. This suggests that deeper product adoption and value-enhancing add-ons increase stickiness and reduce churn risk. 

Qualitative churn reasons supported the quantitative analysis. Leading reasons included poor support interactions, stronger competitor offers, higher competitor speeds, and better competitor value propositions. These findings indicate that churn is multi-causal: some losses are internally driven through service experience or onboarding gaps, while others reflect external market pressure and competitive positioning.

Based on these findings, the report recommends a prioritised retention strategy focused on six areas: reducing early-life churn, converting month-to-month customers to longer commitments, protecting high-value at-risk accounts, increasing adoption of sticky support services, reducing payment friction, and improving customer support quality alongside competitive response capability. These actions should outperform blanket discounting or generic retention campaigns because they target segments where churn probability and commercial value at risk are highest. 

In summary, the analysis shows that churn is concentrated, measurable, and partially preventable. For a SaaS-style subscription business, the fastest route to improved retention is not broad incentives across the whole base, but focused intervention in onboarding, pricing, commitment design, service adoption, billing experience, and customer success execution. Businesses that operationalise these insights should expect stronger revenue retention, higher customer lifetime value, and more efficient long-term growth.

# 1. ASK

## 1. Business Problem

Customer churn is one of the most commercially significant challenges in any recurring revenue business. When customers leave, revenue is lost immediately, future lifetime value disappears, and the business must spend more on acquisition simply to replace lost demand. Sustained churn also weakens forecasting accuracy, reduces growth efficiency, and limits resources available for product improvement.

For leadership teams, churn is not simply an operational metric. It is often a symptom of deeper issues such as weak onboarding, poor product fit, pricing friction, low engagement, inadequate support, or misaligned contract structures. Identifying the underlying causes allows a business to move from reactive retention activity to targeted strategic action.

Although this dataset originates from the telecom sector, it is highly relevant as a proxy for SaaS and subscription businesses because it contains many of the same commercial dynamics: recurring billing, contract choices, tenure, service adoption, pricing levels, support usage, and customer value indicators. 

---

## 2. My Analytical Approach

I approach business problems by separating them into four clear components.

First, the **business problem** defines the commercial issue that requires action. Second, the **research aim** states what the analysis is intended to achieve overall. Third, the **research objectives** break that aim into a small number of essential analytical goals that must all be completed to satisfy the aim. Fourth, the **business questions** translate those objectives into practical stakeholder questions that support decision-making.

This structure helps ensure the analysis remains commercially focused, logically organised, and directly tied to decisions rather than becoming a generic review of available data.

---

## 3. Research Aim

The aim of this research is to identify the primary drivers of customer churn and determine where the business has the strongest opportunities to improve retention.

This matters because reducing churn protects recurring revenue, increases customer lifetime value, and improves overall growth efficiency. The purpose of the analysis is therefore not only to explain churn, but to guide commercially viable action.

---

## 4. Research Objectives

To fulfil the research aim, this analysis will focus on four core objectives:

1. Identify the customer segments with the highest churn risk.
2. Assess whether tenure, contract type, pricing, and service adoption are associated with churn outcomes.
3. Evaluate whether high-value customers are being lost disproportionately.
4. Translate findings into prioritised retention opportunities for the business.

---

## 5. Key Business Questions

1. Which customers are most likely to churn?
2. Are newer customers leaving before reaching long-term value?
3. Does month-to-month billing create higher churn risk than longer-term contracts?
4. Are higher-paying customers receiving insufficient value?
5. Which products or services appear to improve retention and customer stickiness?
6. Are valuable customers being lost unnecessarily?
7. Which actions should leadership prioritise first for fastest impact?
8. Where should retention budget be invested for best return?

---

## 6. How These Components Differ

- **Business Problem**: The commercial issue requiring action.  
- **Research Aim**: The overall outcome the analysis seeks to achieve.  
- **Research Objectives**: The essential analytical goals required to achieve that aim.  
- **Business Questions**: The practical decision-making questions stakeholders want answered.

Using this structure demonstrates disciplined problem solving and keeps the analysis tied to business value.

---

## 7. Stakeholders

- Head of Product  
- Product Manager / Product Owner  
- Customer Success Lead  
- Revenue / Growth Lead  
- Finance Leadership  
- Senior Leadership Team

Each stakeholder group would use the findings differently, from roadmap prioritisation and onboarding improvements to revenue forecasting and retention investment decisions.

---

## 8. Success Metrics

The effectiveness of this analysis would be measured through:

- Overall churn rate  
- Churn rate by segment  
- Churn by contract type  
- Churn by tenure band  
- Churn by pricing tier  
- Average customer tenure  
- High-value customer churn rate  
- Estimated revenue at risk from churned segments  
- Size of priority retention opportunities

---

## 9. Scope

This project focuses on descriptive analytics, segmentation, commercial insight generation, and strategic recommendations using the available dataset.

It does not aim to build a production-ready predictive model or establish strict causation. Instead, the objective is to identify robust patterns that can support better commercial decisions.

---

## 10. Why This Matters to a Subscription / SaaS Business

In subscription models, retention is often a stronger growth lever than acquisition alone. A retained customer continues generating revenue, improves payback on acquisition spend, increases upsell potential, and contributes to a more stable revenue base.

Reducing churn can therefore improve multiple outcomes simultaneously:

- Higher recurring revenue  
- Improved customer lifetime value  
- Lower acquisition pressure  
- Better forecasting confidence  
- Greater efficiency of sales and marketing spend  
- Stronger long-term growth economics

For SaaS businesses, even modest improvements in churn can compound materially over time.

---

## Summary of Ask Phase

This phase established the commercial context for the analysis by defining customer churn as a core growth challenge for any subscription business. Churn reduces recurring revenue, increases pressure on new customer acquisition, and weakens long-term efficiency. The project therefore framed churn not simply as an operational metric, but as a strategic issue linked to onboarding, pricing, contract structure, customer value perception, service adoption, and retention performance.

A clear analytical framework was also set. The business problem was translated into a focused research aim, supported by specific objectives and stakeholder-led business questions. This ensured the project began with commercial clarity: understanding which customers are most at risk, what factors are associated with churn, and where the business has the strongest opportunities to improve retention and protect long-term customer value.

With the problem now clearly defined, the next step is to assess whether the available data is suitable to answer these questions effectively. Before analysis can begin, it is necessary to understand the source of the dataset, how it is structured, what each variable represents, and whether the data is sufficiently credible, relevant, and complete for decision-making.

Phase 2, Prepare, will therefore evaluate the IBM Telco Customer Churn dataset as the foundation for this case study. It will review data origin, structure, strengths, limitations, and commercial relevance, while explaining why a telecom subscription dataset can serve as a credible proxy for SaaS retention analysis.

# 2. Prepare

## 1. Purpose of This Phase

The Prepare phase focused on selecting a dataset that could credibly answer the core business problem: customer churn reducing recurring revenue and creating pressure on future growth. Before any cleaning or analysis begins, it is important to confirm that the source data is relevant, sufficiently detailed, and commercially realistic. If the wrong dataset is chosen, even strong analysis can lead to weak or misleading conclusions.

For this case study, the aim was not simply to find any churn dataset, but to identify one that reflects how subscription businesses operate. Leadership teams need evidence on why customers leave, which segments are highest risk, and where retention effort should be prioritised. That requires data containing customer lifecycle, pricing, product usage, and outcome variables.

This phase therefore ensured the project started with a reliable analytical foundation and that later recommendations would be grounded in realistic business conditions rather than theoretical assumptions.

---

## 2. Data Source

The dataset selected for this project was the IBM Telco Customer Churn Dataset. It contains 7,043 customer records and 33 variables describing customer characteristics, subscription products, billing arrangements, tenure, value indicators, and churn outcomes.

Although the original context is a telecommunications provider, the commercial mechanics are highly relevant to subscription businesses. Customers pay recurring charges, choose between contract types, adopt additional services, interact with support functions, and eventually either retain or cancel.

The file was imported into Google Sheets as the main working environment. This enabled efficient spreadsheet-based analysis through formulas, pivot tables, filtering, chart creation, and dashboard development. For a portfolio case study of this scale, spreadsheets were an effective tool because they balance analytical capability with accessibility and speed.

---

## 3. Why This Dataset Was Selected

This dataset was selected because it closely resembles the commercial model used by many SaaS and recurring revenue businesses. While the sector differs, the underlying business questions are similar: how to acquire customers efficiently, increase retention, grow lifetime value, and reduce avoidable churn.

Several characteristics made it particularly suitable.

- **Recurring Revenue Model**  
Customers generate monthly revenue over time rather than through one-off transactions. This makes churn financially important because lost customers reduce future predictable income.
- **Contract Choices**  
Customers can remain on flexible month-to-month terms or commit to longer contracts. This mirrors SaaS models that use monthly versus annual plans, where commitment level often influences retention.
- **Product Packaging and Add-ons**  
The presence of multiple services and optional features creates opportunities to analyse whether broader product adoption improves stickiness and customer longevity.
- **Pricing Sensitivity**  
Monthly and total charges allow investigation into whether higher-paying customers are more loyal, more demanding, or more likely to leave.
- **Lifecycle Signals**  
Tenure data allows analysis of early churn versus mature customer churn, which is critical because many subscription businesses lose customers shortly after onboarding.
- **Commercial Credibility**  
The dataset supports realistic management questions rather than abstract statistical exercises, making it stronger for portfolio use.

Overall, it offered the right balance of analytical depth, business realism, and practical usability.

---

## 4. Data Structure

The dataset consists of one primary table where each row represents a single customer account. This flat structure is useful because it allows rapid segmentation and pivot-based analysis without requiring joins across multiple tables.

Variables can be grouped into commercially meaningful categories.

### Customer Profile

- Gender  
- Senior Citizen  
- Partner  
- Dependents  
- Geography fields

These variables help identify whether certain customer groups experience materially different churn patterns. While demographic factors should be handled carefully, they can still highlight where service design or support accessibility may need improvement.

### Commercial Variables

- Contract type  
- Payment method  
- Monthly Charges  
- Total Charges

These are central to monetisation and retention analysis. Contract type often correlates strongly with churn, while pricing variables help assess value concentration and revenue risk.

### Product Adoption Variables

- Internet service  
- Phone service  
- Security  
- Backup  
- Device protection  
- Tech support  
- Streaming services

These fields help test whether customers using more services are less likely to leave. In subscription businesses, deeper product adoption often increases switching costs and perceived value.

### Relationship Variables

- Tenure Months  
- CLTV

These variables indicate customer maturity and estimated value. They are useful for distinguishing between short-term churn noise and strategically important churn among valuable customers.

### Outcome Variables

- Churn Label  
- Churn Value  
- Churn Reason

These fields provide the measurable business outcome of interest. Without a clear churn label, it would be difficult to evaluate risk factors or prioritise actions.

This structure is strong because it combines profile, commercial, behavioural, and outcome data in one usable model.

---

## 5. Storage and Working Environment

Google Sheets was used as the main working environment, with files stored in Google Drive.

This approach was chosen deliberately. For a dataset of this size, spreadsheets are more than capable of supporting robust business analysis while allowing faster iteration than heavier technical tools. They are especially effective when the goal is exploratory analysis, stakeholder-ready visuals, and transparent logic.

Key benefits included:

- Rapid filtering and sorting of segments  
- Pivot tables for churn comparisons  
- Formula-driven helper columns and calculations  
- Fast chart creation for storytelling  
- Easy version control through cloud storage  
- Simple sharing and portability

Using Google Sheets also reflects how many commercial teams actually work. Product, growth, finance, and customer success teams frequently rely on spreadsheets for decision-making, so demonstrating strong spreadsheet capability is commercially relevant.

---

## 6. Data Credibility and Suitability

The dataset was considered credible and suitable because it contains many of the variables a business would realistically use when investigating churn.

Strengths include:

- Clear churn outcomes  
- Revenue measures  
- Contract and billing data  
- Product usage indicators  
- Tenure and lifetime value signals  
- Large enough sample for segmentation analysis

From a business perspective, the most important factor was not whether the dataset was perfect, but whether it could support sound decision-making logic. In this case, it can.

It allows investigation of questions such as:

- Are new customers churning early?  
- Are flexible contracts increasing risk?  
- Are premium customers leaving?  
- Do support-related add-ons improve retention?  
- Which groups should be prioritised first?

That makes it highly suitable for a product and growth-oriented churn case study.

---

## 7. Limitations

No dataset is perfect, and acknowledging limitations improves credibility.

Key limitations include:

- The source industry is telecom rather than SaaS  
- It is historical rather than live operational data  
- Some consumer variables may be less relevant to B2B contexts  
- External factors such as competitors or macroeconomics are absent  
- Customer behaviour may reflect the market conditions of the time

These limitations mean findings should be interpreted directionally rather than literally transferred into every SaaS business.

However, this does not reduce the value of the project. Hiring managers are typically assessing analytical thinking, commercial judgement, and ability to turn imperfect data into useful recommendations. Working responsibly with constraints is part of real analysis.

---

## 8. Privacy and Ethics

The dataset is publicly available and suitable for educational and portfolio use. No sensitive personal customer information is being exposed through this project.

Even where data is anonymised, ethical standards still matter. Analysis should avoid simplistic assumptions about demographic groups and focus on improving customer outcomes rather than exploiting vulnerable segments.

For that reason, recommendations in this case study are centred on:

- Better onboarding  
- Stronger product adoption  
- Fair pricing and contract design  
- Improved support experience  
- Targeted retention based on behaviour and value

This reflects a responsible use of analytics aligned with long-term customer trust.

---

## 9. How This Data Supports The Aim

The project aim is to identify churn drivers and recommend commercially viable retention actions.

This dataset supports that aim because it links customer behaviour, pricing structure, product choices, and churn outcomes in one place. That enables direct testing of the core business questions set during the Ask phase.

Examples include:

- Which customer segments churn most often?  
- Does churn cluster in the first six months?  
- Are month-to-month customers higher risk?  
- Are high-paying customers being lost?  
- Which services correlate with stronger retention?  
- Where would intervention create the greatest revenue impact?

Because the dataset includes both risk indicators and value indicators, it supports smarter prioritisation. Businesses should not only reduce churn volume, but reduce the churn that matters most commercially.

---

## 10. Deliverable From This Phase

The output of the Prepare phase was a credible, relevant, and well-understood dataset ready for cleaning and transformation.

At this stage, the project had confirmed:

- The business relevance of the source data  
- The available variables for analysis  
- The limitations requiring careful interpretation  
- The tools and environment for execution  
- Confidence that the dataset could answer the original business questions

This created a strong foundation for the next phase.

---

## Summary of Prepare Phase

The Prepare phase established a strong foundation for the project by selecting a commercially relevant dataset, validating its suitability, and understanding how its structure could be used to answer the core churn questions. It confirmed that the IBM Telco Customer Churn dataset is a credible proxy for a subscription business because it contains recurring revenue signals, customer lifecycle data, contract choices, pricing variables, product adoption metrics, and clear churn outcomes.

This phase also clarified the strengths and limitations of the source data, ensuring that future findings would be interpreted responsibly. By assessing data credibility, storage environment, privacy considerations, and alignment to the business aim, the project moved beyond simply obtaining data and instead created a clear analytical starting point for meaningful decision-making.

With the dataset selected and assessed, the next priority is ensuring the data is clean, consistent, and analysis-ready. Raw datasets often contain missing values, inconsistent formats, duplicate records, and fields that need restructuring before reliable insights can be produced.

The Process phase will focus on cleaning the dataset, validating integrity, creating helper columns, and preparing a dependable working model for churn analysis.

# 3. PROCESS

## Purpose of This Phase

The Process phase focused on converting a credible but raw source dataset into a clean, dependable and analysis-ready working file. Although the IBM Telco Customer Churn dataset was already structured, raw datasets often contain formatting inconsistencies, blanks, duplicated records, incorrect data types or values that reduce trust in later analysis. If these issues are not addressed early, churn rates, segment comparisons and commercial recommendations can become misleading.

For this case study, the objective was to create a version of the dataset that could be analysed confidently in Google Sheets, with clear documentation of each transformation. This ensured that any conclusions presented to stakeholders were based on reliable inputs rather than spreadsheet errors or poor data hygiene.

---

## Working Environment and File Structure

Google Sheets was selected as the primary processing tool because it is accessible, fast to iterate in, and well suited to structured datasets of this size (7,043 rows). It also supports formulas, filters, pivot tables, validation rules and collaborative working.

To maintain control and transparency, the workbook was structured into three tabs:

### 1. Raw_Data

Contained the original imported Excel dataset with no edits.

### 2. Clean_Data

Contained the transformed and validated version used for analysis.

### 3. Analysis

Contained pivot tables, summaries, charts and stakeholder outputs.

This structure created a clear audit trail. The original source remained untouched, cleaning activity was separated from reporting, and any step could be reviewed or reversed if required.

---

## Data Import and Integrity Controls

The original Excel file was first imported into Google Sheets and reviewed to confirm:

- expected row count and column count  
- headers imported correctly  
- no columns shifted or truncated  
- special characters displayed correctly  
- dates, currency and numeric fields retained their values

This initial check matters because import errors can silently corrupt downstream analysis. Confirming the dataset loaded correctly protected the integrity of every later step.

---

## Duplicate Record Checks

Customer-level churn analysis assumes each row represents one customer. Duplicate rows would inflate totals, distort churn percentages and overstate certain segments.

Using the unique `CustomerID` field, duplicate checks were performed using Google Sheets data cleanup tools and formula checks such as:

=COUNTIF($A$2:A2,A2)

Any repeated IDs were investigated and removed where appropriate.

This step was especially important because decisions such as “which contract type churns most” rely on accurate customer counts rather than duplicated records.

---

## Text Cleaning and Standardisation

Categorical fields such as Contract, Payment Method, Churn Label and service add-ons needed consistent labels before analysis.

Raw text values were checked for:

- leading or trailing spaces  
- hidden non-printing characters  
- inconsistent capitalisation  
- spelling variants  
- accidental blanks

Functions such as:

=TRIM(CLEAN(A2))

were used to normalise text values.

For example, entries like `Yes`,  `yes`, and `YES` would be treated as separate categories in pivot tables if left uncleaned. Standardising values ensured accurate grouping and prevented false segmentation.

---

## Numeric Conversion and Formatting

Several commercially important fields such as:

- Monthly Charge  
- Total Charges  
- Tenure Months  
- CLTV

were checked to ensure they were stored as numbers rather than text.

Where required, conversion formulas such as:

=VALUE(A2)

were used.

This matters because text-formatted numbers cannot be reliably summed, averaged or used in charts. If Monthly Charge remained as text, pricing analysis and revenue-weighted churn conclusions would be unreliable.

---

## Missing Values and Blank Field Review

Blank cells were assessed to distinguish harmless gaps from commercially important missing data.

Checks were performed on fields including:

- CustomerID  
- Churn Label  
- Contract  
- Monthly Charge  
- Tenure Months  
- CLTV

Rows missing critical identifiers or target variables were reviewed and removed where necessary. Less important optional blanks were retained but noted.

This prevented situations where customers with unknown churn status or missing tenure data distorted churn trends.

---

## Helper Columns for Faster Analysis

To support efficient analysis in later phases, additional calculated fields were created in the `Clean_Data` tab.

Examples included:

### Tenure Band

Grouped customers into lifecycle stages such as:

- 0 to 6 months  
- 7 to 12 months  
- 13 to 24 months  
- 24+ months

Used to test whether churn was concentrated in early tenure customers.

### Monthly Charge Band

Segmented customers into low, medium and high price tiers.

Used to test whether premium-paying customers were more likely to leave.

### Churn Flag

Converted Yes/No churn labels into 1/0 numeric values.

Useful for quick averages and churn-rate calculations.

### High Value Customer Flag

Used CLTV to classify customers into higher-value and standard groups.

Important for identifying whether the business was losing its most valuable accounts.

These helper columns reduced repetitive manual work and made later pivot analysis faster and more commercially focused.

---

## Validation Checks

Before moving into analysis, several final quality checks were completed:

- row counts matched expectations after cleaning  
- no duplicate CustomerIDs remained  
- churn Yes + No totals reconciled to total customers  
- numeric columns calculated correctly  
- filters and pivot tables grouped categories as expected

Validation is a critical but often overlooked step. It ensures the cleaning process has improved the dataset rather than introduced new errors.

---

## Why This Phase Matters Commercially

The business objective was to identify real drivers of churn and prioritise retention actions. That is only possible when the underlying data is dependable.

For example:

- If duplicates remain, churn rates can be overstated  
- If contract labels are inconsistent, risk by contract type becomes misleading  
- If tenure is not numeric, lifecycle churn trends fail  
- If CLTV is inaccurate, high-value retention opportunities may be missed

Strong processing work therefore protects decision quality. It converts raw data into a trusted asset that leadership can use confidently.

---

## Summary of Process Phase

During the Process phase, the raw Excel dataset was imported into Google Sheets and converted into a controlled working environment using separate Raw_Data, Clean_Data and Analysis tabs. Duplicate records were checked, text fields were standardised, numeric columns were corrected, missing values were reviewed, and helper columns were created to support faster segmentation. Final validation checks were then completed to ensure totals reconciled and the dataset was dependable for decision-making.

This phase was essential because churn analysis is only as strong as the quality of the underlying data. By investing time in data integrity, the project reduced the risk of misleading conclusions and created a reliable foundation for commercial insight generation.

With a clean and validated dataset now in place, the next step is to explore the data for patterns, relationships and commercially useful signals. The Analyse phase will focus on identifying which customer segments are most likely to churn, where revenue is most at risk, and which retention opportunities appear highest priority.

Using pivot tables, formulas and structured comparisons in Google Sheets, the analysis will test the original business questions around contract type, tenure, pricing, support add-ons and customer value. The goal is to move from prepared data to actionable insight.

# 4. ANALYSE

## 1. Purpose of This Phase

The Analyse phase converts a cleaned and validated dataset into practical insight. Following the Process phase, the data was confirmed as analysis-ready through duplicate checks, standardisation, helper columns, and final validation controls. This created a reliable base for decision-making rather than exploratory guesswork. 

For this case study, the objective was not simply to report churn percentages. The objective was to understand *where churn risk sits, what appears to drive it, which customers matter most financially, and where leadership should prioritise retention effort for best return*. This directly supports the original research aim: identify the primary drivers of churn and determine where the business has the strongest opportunities to improve retention. 

Using the telecom dataset as a proxy for a subscription SaaS business, the analysis focused on revenue protection, growth efficiency, onboarding performance, pricing perception, product stickiness, and customer lifetime value.

---

## 2. Analysis Methodology

The analysis was structured around a practical commercial framework:

1. Establish the overall churn baseline.
2. Segment churn by major behavioural and commercial drivers.
3. Compare segment churn rates against the company average.
4. Identify areas where customer losses are most severe.
5. Translate patterns into prioritised business opportunities.

Google Sheets pivot tables, helper columns, averages, counts, and comparative segment analysis were used throughout. Churn was analysed using binary churn flags and labelled outcomes, allowing churn percentages to be calculated efficiently using averages of 1/0 values. 

The core principle of the phase was that every output should answer one of the following:

- Who is churning?
- When are they churning?
- Why might they be churning?
- Which customers matter most commercially?
- What action should be taken first?

This ensured the work remained decision-oriented rather than descriptive.

---

## 3. Priority Questions

The analysis was designed to answer the key business questions established in Phase 1:

1. Which customers are most likely to churn?
2. Are newer customers leaving before reaching long-term value?
3. Does month-to-month billing create higher churn risk than longer contracts?
4. Are higher-paying customers receiving insufficient value?
5. Which products or services improve retention?
6. Are valuable customers being lost unnecessarily?
7. Which actions should leadership prioritise first?
8. Where should retention budget be invested for best return? 

---

## 4. Detailed Analysis Steps

---

## 4.1 Overall Churn Baseline

### Overview of the Step

The first step was to establish the headline churn rate across the full customer base. This provides the benchmark against which every segment can be compared.

### Columns Used In Each Step

- CustomerID  
- Churn Label / Churn Numeric Flag

### What We Are Looking For

- Total customers
- Total churned customers
- Overall churn %

### Why Each Analysis Matters Commercially

Without a baseline, segment-level findings lack context. A 35% churn rate may be alarming if company average is 26.5%, but less meaningful if baseline were already 34%.

### Required Outputs

- Total customers
- Churned customers
- Overall churn %

### Results

- Total Customers: **7,043**
- Total Churned Customers: **1,869**
- Overall Churn Rate: **26.5%**

This indicates more than one in four customers left during the measured period, representing a material recurring revenue problem requiring intervention. 

---

## 4.2 Churn by Contract Type

### Overview of the Step

Contract type was analysed to assess whether commitment level influences retention outcomes.

### Columns Used In Each Step

- Contract
- Churn Numeric Flag

### What We Are Looking For

- Whether short-term contracts churn materially more than long-term contracts

### Why Each Analysis Matters Commercially

Contract structure influences switching friction, commitment, and customer intent. If monthly plans churn heavily, plan design becomes a growth lever.

### Required Outputs

Churn rate by contract type.

### Results

- Month-to-month: **42.7%**
- One-year: **11.3%**
- Two-year: **2.8%**

This is one of the strongest findings in the dataset. Month-to-month customers churn at over **15x** the rate of two-year customers. This strongly suggests that low-commitment customers should be the first retention priority. 

---

## 4.3 Churn by Tenure Band

### Overview of the Step

Tenure bands were used to determine *when* churn occurs in the customer lifecycle.

### Columns Used In Each Step

- Tenure Months
- Tenure Band
- Churn Numeric Flag

### What We Are Looking For

- Whether churn is concentrated early in the lifecycle
- Whether retention improves over time

### Why Each Analysis Matters Commercially

Early churn is expensive. Acquisition spend has already been incurred, while lifetime value has not yet been realised.

### Required Outputs

Churn rate by tenure band.

### Results

- 0 to 6 months: **52.9%**
- 24+ months: **14.0%**

The first six months are the clear danger zone. Customers are leaving before becoming profitable long-term accounts, indicating likely onboarding, activation, or expectation-setting issues. 

---

## 4.4 Churn by Monthly Charge Band

### Overview of the Step

Monthly pricing bands were analysed to test whether higher-paying customers are at greater risk.

### Columns Used In Each Step

- Monthly Charge
- Monthly Charge Band
- Churn Numeric Flag

### What We Are Looking For

- Whether churn rises with price

### Why Each Analysis Matters Commercially

Losing premium customers damages revenue faster than losing low-value customers. It may also indicate weak value perception.

### Required Outputs

Churn rate by price band.

### Results

- High monthly charge band: **35.5%**
- Low monthly charge band: **10.9%**

Higher-paying customers churn at more than triple the rate of low-paying customers. This suggests premium pricing may not be matched by perceived value, service quality, or competitive differentiation. 

---

## 4.5 Churn by Payment Method

### Overview of the Step

Payment method was assessed as a proxy for billing friction and customer commitment.

### Columns Used In Each Step

- Payment Method
- Churn Numeric Flag

### What We Are Looking For

- Whether manual payment methods show higher churn

### Why Each Analysis Matters Commercially

Billing friction often drives preventable churn. Auto-pay customers are typically more embedded and operationally easier to retain.

### Required Outputs

Churn rate by payment method.

### Results

- Electronic Check: **45.3%**
- Automatic methods (Credit Card / Bank Transfer): **below 17%**

Electronic check users are a major outlier. This may indicate friction, lower engagement, or a weaker-quality customer segment. It also presents a relatively clear operational intervention through payment migration campaigns.

---

## 4.6 Churn by Service Adoption

### Overview of the Step

Add-on services were reviewed to identify whether deeper product adoption improves retention.

### Columns Used In Each Step

- Tech Support
- Online Security
- Online Backup
- Device Protection
- Churn Numeric Flag

### What We Are Looking For

- Whether customers using additional services churn less

### Why Each Analysis Matters Commercially

Customers using more features are typically stickier, more satisfied, and harder for competitors to displace.

### Required Outputs

Churn comparisons between service adopters vs non-adopters.

### Results

Customers without Online Security or Tech Support churned at roughly **42%**, versus around **15% to 20%** for customers who had these services.

This suggests product bundling and cross-sell strategies may improve retention while also increasing ARPU. 

---

## 4.7 High-Value Customer Risk

### Overview of the Step

Customer lifetime value (CLTV) was used to assess whether valuable customers are being lost.

### Columns Used In Each Step

- CLTV
- High Value Customer Flag
- Churn Numeric Flag

### What We Are Looking For

- Churn rate among high-value customers
- Whether premium value is adequately protected

### Why Each Analysis Matters Commercially

All churn is not equal. Losing a small number of valuable customers can create disproportionate revenue loss.

### Required Outputs

- High-value churn %
- Average CLTV by churn status

### Results

- High Value churn rate: **22.4%**
- Standard churn rate: **30.6%**
- Avg CLTV Churned: **$4,149**
- Avg CLTV Retained: **$4,491**

Higher-value customers churn less than standard customers, which is positive. However, churn still exists in this segment and remains expensive when it happens. Protecting even a modest number of these accounts could generate strong ROI. 

---

## 4.8 Churn Reasons

### Overview of the Step

Qualitative churn reasons were reviewed to move from correlation toward likely causation.

### Columns Used In Each Step

- Churn Reason

### What We Are Looking For

Repeated themes that indicate fixable operational or product issues.

### Why Each Analysis Matters Commercially

Knowing *why* customers leave improves prioritisation and reduces wasted retention spend.

### Required Outputs

Top ranked churn reasons.

### Results

Top reported reasons:

1. Attitude of support person (192)
2. Competitor offered higher download speeds (189)
3. Competitor offered more data (162)
4. Don't know (154)
5. Competitor made better offer (140)

This points to two broad risk areas:

- Customer experience and service quality
- Competitive product / pricing pressure

---

## 5. Overview of All Results

The strongest patterns were clear and commercially actionable:

1. **Contract length is the largest churn lever**  
   Month-to-month customers are dramatically more likely to leave than contracted customers.

2. **Early lifecycle churn is severe**  
   Over half of customers in their first six months churned, implying onboarding weakness.

3. **Premium customers require stronger value delivery**  
   High-paying customers churn materially faster than low-paying customers.

4. **Billing behaviour matters**  
   Electronic check customers are a high-risk segment suitable for targeted migration.

5. **Product adoption improves retention**  
   Support and security services correlate with materially lower churn.

6. **Support quality and competitors both matter**  
   Churn is driven by both internal experience failures and external market pressure.

7. **Retention budget should be prioritised, not spread evenly**  
   The best return is likely in first-6-month customers, month-to-month plans, high-charge users, and high-value at-risk accounts.

---

## 6. Summary of Analysis Phase

The Analyse phase transformed a cleaned dataset into a clear business picture of churn risk. While overall churn sits at 26.5%, losses are not evenly distributed. Risk is concentrated among month-to-month customers, early-tenure users, high-charge segments, manual payers, and customers with lower product adoption. This means churn should be managed through targeted intervention rather than broad generic retention campaigns.

The findings also show that churn is multi-causal. Some losses appear driven by internal factors such as support experience and onboarding, while others reflect competitive pressure and pricing/value gaps. This is valuable because it means leadership should combine product, pricing, lifecycle, and customer success responses rather than relying on a single tactic.

With analysis complete, the next step is to convert these findings into concise dashboards, executive visuals, and a stakeholder-ready narrative that highlights priorities, trade-offs, and recommended action areas.

# 5. SHARE

## Purpose of This Phase

The Share phase converts analysis into decisions.

A strong analysis is only practical when stakeholders can quickly understand what was found, why it matters, and what should happen next. In this project, the objective is to communicate churn insights in a clear, executive-friendly format using visuals created in Google Sheets and supported by concise business commentary.

For a portfolio case study, this phase also demonstrates capabilities beyond technical analysis:

- stakeholder communication  
- commercial judgement  
- prioritisation  
- data storytelling  
- product thinking  
- presentation quality

The intended audience includes hiring managers, Product leaders, Customer Success teams, Growth teams, and senior decision-makers reviewing whether insights can be translated into action. 

---

## Primary Deliverables

### Dashboard Output

The core Share deliverable is a Google Sheets dashboard containing summary metrics and six charts designed to explain churn patterns quickly.

### Supporting GitHub Repository

The written report and supporting files are intended for public portfolio use, including:

- markdown report  
- chart screenshots  
- cleaned dataset documentation  
- methodology notes  
- README summary

This mirrors how analysts often communicate findings internally and showcase work externally.  

---

# Executive Summary

Across 7,043 customers, 1,869 churned during the measured period, creating an overall churn rate of **26.5%**. This is high for any subscription business and indicates significant retention leakage.  

The data shows churn is not evenly distributed. It is concentrated in identifiable risk groups:

- new customers in their first six months  
- month-to-month contract customers  
- higher-paying customers  
- customers using manual payment methods  
- customers without support or security add-ons

This is important because concentrated churn is easier to address than random churn. It means the business can target retention investment where impact is highest.

The analysis also suggests that many churn drivers are controllable rather than structural. Several leading reasons relate to service experience, competitor offers, billing friction, and weak product attachment. This creates realistic opportunities for Product, Customer Success, and Revenue teams to intervene.  

---

# Visual Evidence and Business Interpretation

## Chart 1: Churn Rate by Contract Type

### Purpose

To assess whether billing commitment level is associated with retention outcomes.

### Key Findings

- Month-to-month customers churn at **42.7%**
- One-year customers churn at **11.3%**
- Two-year customers churn at **2.8%**

### Commercial Interpretation

This is one of the clearest findings in the dataset. Flexible monthly customers are far less stable than contracted customers.

For a SaaS business, this supports migration strategies from monthly plans to annual agreements through pricing incentives, onboarding offers, or feature bundles.

### Stakeholder Message

Contract design is not just a pricing decision. It is a retention lever.    

---

## Chart 2: Churn Rate by Tenure Band

### Purpose

To identify when customers are most likely to leave.

### Key Findings

- 0 to 6 months churn: **52.9%**
- 24+ months churn: **14.0%**

### Commercial Interpretation

The first six months are the primary danger zone. This suggests onboarding, activation, expectation-setting, or early support quality may be underperforming.

From a revenue perspective, customers leaving before payback make growth less efficient.

### Stakeholder Message

Retention should begin immediately after sale, not when cancellation signals appear.    

---

## Chart 3: Churn Rate by Monthly Charge Band

### Purpose

To test whether pricing level correlates with churn risk.

### Key Findings

- High monthly charge customers churn at **35.5%**
- Low monthly charge customers churn at **10.9%**

### Commercial Interpretation

Higher-paying customers are over three times more likely to churn than low-paying customers.

This may reflect weak perceived value, poor packaging, service issues, or stronger competitive targeting of premium accounts.

### Stakeholder Message

Protecting premium accounts can generate better ROI than broad discounting across the whole base.    

---

## Chart 4: Churn Rate by Payment Method

### Purpose

To evaluate whether billing experience influences churn.

### Key Findings

- Electronic check churn: **45.3%**
- Automatic methods such as credit card / bank transfer: below **17%**

### Commercial Interpretation

Manual payment methods may create recurring cancellation moments where customers reassess value each billing cycle.

Operationally, this means billing journeys can be a retention lever, not just an admin process.

### Stakeholder Message

Retention improvement may come from operational fixes, not only product changes.  

---

## Chart 5: Churn Rate by Tech Services

### Purpose

To assess whether add-on services increase product stickiness.

### Key Findings

- Customers without Online Security or Tech Support churn at roughly **42%**
- Customers with these services churn at roughly **15%**

### Commercial Interpretation

This is strong evidence that deeper product adoption correlates with retention.

For SaaS companies, feature adoption often predicts loyalty better than demographics.

### Stakeholder Message

Upsell can be a retention strategy when it increases real customer value. 

---

## Chart 6: Top 10 Churn Reasons

### Purpose

To move from statistical patterns into root-cause understanding.

### Key Findings

Top cited reasons include:

1. Attitude of support person (192)
2. Competitor offered higher download speeds (189)
3. Competitor offered more data (162)
4. Don't know (154)
5. Competitor made better offer (140)

### Commercial Interpretation

These reasons cluster into three themes:

#### 1. Customer Experience Failures

Poor support interactions can directly trigger churn.

#### 2. Competitive Value Pressure

Competitors are winning on performance and offer strength.

#### 3. Insight Gaps

A meaningful number of customers leave without a clearly captured reason.

### Stakeholder Message

Churn reduction requires cross-functional ownership spanning Product, Service, Pricing, and Research. 

---

# Answering the Original Business Questions

## 1. Which customers are most likely to churn?

The analysis shows churn is concentrated within specific behavioural segments rather than spread evenly across the customer base. The highest-risk groups include month-to-month customers (42.7% churn), customers in their first 0-6 months (52.9%), customers in the high monthly charge band (35.5%), electronic check users (45.3%), and customers without Online Security or Tech Support (around 42%). This indicates churn can be predicted using business signals such as commitment level, lifecycle stage, pricing exposure, payment behaviour, and product adoption.  

Targeted retention is more efficient than generic campaigns. Instead of offering incentives across the full customer base, leadership can focus budget and operational effort on segments where churn risk is highest and intervention is most likely to create measurable ROI.

## 2. Are newer customers leaving before reaching long-term value?

Yes. Customers in their first six months churn at 52.9%, far above the 14.0% churn rate seen among customers with 24+ months tenure. This strongly suggests that many customers are leaving before reaching long-term value contribution, reducing the business's ability to recover acquisition costs and earn profitable recurring revenue over time.  

This makes early retention one of the highest-value opportunities in the dataset. Improving onboarding, activation, education, and first-use success could reduce churn before customers disengage permanently.

## 3. Does month-to-month billing create higher churn risk than longer-term contracts?

Yes. Month-to-month customers churn at 42.7%, compared with 11.3% for one-year contracts and only 2.8% for two-year contracts. Contract length is one of the strongest predictors of retention in the analysis.  

This is important because billing structure is controllable. The business can redesign packaging, incentives, and upgrade journeys to move suitable customers into longer-term commitments, increasing revenue predictability while lowering churn exposure.

## 4. Are higher-paying customers receiving insufficient value?

The data strongly suggests risk among premium-paying customers. Customers in the high monthly charge band churn at 35.5%, versus only 10.9% in the low band. Higher price alone does not prove dissatisfaction, but it often signals a gap between price paid and value perceived.  

Premium customers usually generate above-average recurring revenue. Losing a smaller number of high-paying customers can damage revenue more than losing a larger number of low-paying customers.

## 5. Which products or services appear to improve retention and customer stickiness?

Customers with Online Security or Tech Support churn at roughly 15%, compared with approximately 42% for customers without those services. This suggests that customers using more embedded or value-enhancing services are substantially less likely to leave.  

For leadership, this means upsell should not only be viewed as revenue expansion. Where add-ons solve real customer needs, they can also function as retention tools by increasing switching costs, usage depth, and overall perceived value.

## 6. Are valuable customers being lost unnecessarily?

Customers classified as High Value churn at 22.4%, compared with 30.6% for Standard customers. This suggests the business may already retain higher-value accounts better than average, but meaningful losses still remain. In addition, non-churned customers have higher average CLTV than churned customers ($4,490.92 vs $4,149.41), confirming that churn destroys future value. 

Even modest improvements in high-value retention can create disproportionate gains in long-term revenue and profitability.

## 7. Which actions should leadership prioritise first for fastest impact?

The strongest near-term priorities are clear from the evidence: reduce early-life churn, convert month-to-month customers into longer contracts, improve support quality, protect premium accounts, and encourage adoption of sticky support services. These opportunities align directly with the largest observed churn concentrations.

Leadership should prioritise initiatives that target known high-risk segments rather than broad untargeted programmes. This improves speed to impact, lowers wasted spend, and makes results easier to measure.

## 8. Where should retention budget be invested for best return?

Retention budget should be concentrated where churn risk and commercial value overlap. Examples include new customers in onboarding, premium monthly customers, customers showing weak product adoption, and customers using high-friction payment methods.

This approach is likely to outperform blanket discounts or mass retention offers because it applies resources where both probability of churn and value at risk are highest. In business terms, smarter allocation often matters as much as larger budgets.

---

# Risks and Limitations

While decision-useful, this analysis should be interpreted responsibly.

- Correlation does not prove causation  
- Dataset represents one business snapshot rather than a live rolling cohort  
- Some churn reasons are incomplete or self-reported  
- External market factors are not fully observable

Even so, the patterns are strong enough to support practical action prioritisation.

---

# Deliverable From This Phase

A stakeholder-ready visual report that transforms churn data into clear business decisions.

Rather than presenting raw tables, the Share phase reframes the analysis into a narrative leaders can act on quickly: where churn is happening, why it matters, and where intervention should begin.

This is the point where analytics becomes decision-useful.

---

# Summary of the Share Phase

The data tells a consistent story: churn is concentrated, predictable, and partially preventable. Customers are most vulnerable early in their lifecycle, monthly contracts underperform sharply, premium users appear underserved, and deeper service adoption improves loyalty.

The visual layer is important because it shortens time to understanding. Decision-makers do not need to inspect formulas or raw data to identify priorities.

Final recommendations focus on converting these insights into specific actions, prioritised initiatives, ownership areas, and practical next steps for improving retention, protecting recurring revenue, and increasing long-term customer value.

## Phase 6: Act

### Turning Insight into Action

Previous phases identified churn patterns across tenure, contract type, pricing, payment behaviour, service adoption and cancellation reasons. This final stage converts those findings into practical actions leadership teams could implement to reduce churn, protect revenue and improve customer lifetime value. :contentReference[oaicite:0]{index=0}

Recommendations remain aligned to the original research aim: identify the main drivers of churn and determine where the business has the strongest opportunities to improve retention. Priorities have been ranked using two lenses: likely business impact and ease of execution, helping focus resources on the initiatives most likely to deliver results.

---

## Executive Priority Summary


| Priority | Initiative                                                 | Primary Owner(s)              | Time Horizon | Expected Outcome                             |
| -------- | ---------------------------------------------------------- | ----------------------------- | ------------ | -------------------------------------------- |
| 1        | Fix early-life churn in first 6 months                     | Product, Customer Success     | 0-90 days    | Reduce highest-risk churn segment            |
| 2        | Convert month-to-month customers to commitment plans       | Revenue, Product              | 0-180 days   | Improve retention and revenue predictability |
| 3        | Protect high-charge / high-value at-risk accounts          | Customer Success, Revenue Ops | 0-90 days    | Preserve valuable revenue base               |
| 4        | Increase adoption of sticky support/security services      | Product, CS, Growth           | 90-180 days  | Improve product retention drivers            |
| 5        | Remove payment friction and migrate electronic check users | Revenue Ops, Finance, Product | 0-120 days   | Lower avoidable churn                        |
| 6        | Improve support quality and competitor response strategy   | CS, Product, Leadership       | 90-365 days  | Address structural churn causes              |


---

## Priority 1: Reduce Early-Life Churn (0-6 Months)

### Why it matters

Customers in their first 0-6 months churn at **52.9%**, making onboarding failure the largest retention issue identified. Many customers are likely not reaching value quickly enough or resolving early friction.

### Actions

- Launch a structured 90-day onboarding journey with milestone guidance and success check-ins  
- Trigger alerts for low engagement or unresolved support issues in the first 60 days  
- Introduce time-to-value measures such as first setup and first core feature use

### KPIs

- 0-6 month churn rate  
- Activation rate  
- First 30-day engagement

### Business impact

Reducing churn in the earliest cohort can deliver fast returns because acquisition spend has already been incurred.

---

## Priority 2: Convert Month-to-Month Customers to Longer Commitments

### Why it matters

Month-to-month customers churn at **42.7%** versus **11.3%** for one-year and **2.8%** for two-year contracts. The implication is a major revenue stability gap.

### Actions

- Introduce annual plan incentives such as discounts or added support  
- Target upgrade prompts after successful onboarding rather than at signup  
- Offer flexible annual contracts with downgrade or pause options

### KPIs

- Contract conversion rate  
- Share of customers on annual plans  
- Churn by contract type

### Business impact

Longer commitments improve retention visibility, forecasting quality and customer payback economics.

---

## Priority 3: Protect High-Charge and High-Value Accounts

### Why it matters

High monthly charge customers churn at **35.5%**, while low charge customers churn at **10.9%**. High-value customers churn less overall, but each lost account carries greater revenue impact.

### Actions

- Build an at-risk score using price tier, tenure, support issues and payment type  
- Prioritise proactive outreach to valuable accounts showing churn signals  
- Offer downgrade paths before cancellation where appropriate

### KPIs

- Churn rate of premium tiers  
- Revenue churn  
- Save rate after intervention

### Business impact

Saving one valuable customer can outweigh multiple lower-value saves, making this a priority area for focused retention effort.

---

## Priority 4: Increase Adoption of Sticky Services

### Why it matters

Customers without Tech Support or Online Security churn at around **42%**, versus roughly **15%** for customers who use these services. These products appear to deepen reliance and increase switching cost.

### Actions

- Bundle support/security into mid-tier and premium plans  
- Offer free 30-day trials to existing customers  
- Promote these services during onboarding and renewal moments

### KPIs

- Add-on attach rate  
- Churn by service adoption status  
- Upgrade conversion rate

### Business impact

Retention often improves most when customer value improves. If these services strengthen outcomes, adoption can create meaningful impact.

---

## Priority 5: Reduce Payment Friction

### Why it matters

Electronic check customers churn at **45.3%**, well above automatic payment methods. From a revenue perspective, billing friction may be driving avoidable cancellations.

### Actions

- Incentivise migration to direct debit or card autopay  
- Simplify billing journeys and payment management  
- Introduce payment reminders and recovery flows

### KPIs

- Autopay adoption rate  
- Payment failure rate  
- Churn by payment method

### Business impact

Billing improvements are often efficient to deliver and can reduce churn without major product change.

---

## Priority 6: Improve Support Experience and Competitor Defensibility

### Why it matters

Top churn reasons include poor support attitude, competitor speed and stronger competitor offers. For leadership, this suggests both service gaps and market pressure.

### Actions

- Retrain support teams on ownership, empathy and first-contact resolution  
- Introduce QA scorecards and post-case satisfaction tracking  
- Feed churn reasons into roadmap and pricing reviews

### KPIs

- Support CSAT  
- First response / resolution time  
- Churn citing support reasons

### Business impact

This shifts the business from reacting to churn after it happens to preventing it through stronger service and sharper positioning.

---

## Recommended Delivery Roadmap

### Short Term (0-90 Days)

- Early-life churn intervention programme  
- Premium account risk alerts  
- Autopay migration campaign  
- Support quality scorecards

### Medium Term (3-6 Months)

- Annual contract conversion programme  
- Sticky add-on bundling and trials  
- Churn risk dashboard by segment

### Longer Term (6-12 Months)

- Pricing/package redesign  
- Competitor feature response roadmap  
- Predictive retention model using behavioural data

---

## How This Answers the Original Business Questions

The analysis confirmed that churn is concentrated in specific segments rather than evenly spread across the customer base. New customers, month-to-month subscribers, high-charge customers, electronic check payers and users without support/security services all carry higher churn risk. This directly answers which customers are most likely to leave and where intervention should be focused first.

It also showed that retention can be improved through a mix of product, commercial and operational changes. Highest near-term opportunities are onboarding improvement, commitment-plan conversion, protecting valuable accounts and reducing payment friction. Longer-term gains depend on stronger competitiveness and support quality. This identifies where leadership should invest retention budget for best return.

---

## Phase 6 Summary

This project began with a broad churn problem and concluded with a focused action plan grounded in evidence. Rather than relying on generic discounts or blanket retention campaigns, the data supports targeted interventions where churn risk and value at stake are highest.

For a SaaS business, the wider lesson is clear: retention improves fastest when teams combine product adoption, lifecycle design, pricing discipline, customer success execution and operational excellence. Businesses that operationalise these insights should expect higher lifetime value, stronger revenue retention and more efficient growth over time.