Business Context
Many of ZoomInfo's (ZI) customers maintain Customer Relationship Management systems
(CRMs) - comprehensive directories that house data on customers and prospects, including
company profiles, contact information, and other relevant business intelligence. These CRMs
serve as the foundation for sales and marketing teams, providing the essential information
needed to identify and engage potential customers.
However, maintaining accurate and current CRM data presents an ongoing challenge. Business
landscapes change rapidly - companies go out of business, merge, acquire competitors, or
undergo restructuring. Without continuous updates, CRM data quickly becomes outdated,
limiting its effectiveness for sales teams.
ZoomInfo addresses this challenge through our "Enrich" service. Enrich allows customers to
integrate their CRM systems directly with ZI's extensive database. Using a proprietary
matching algorithm, we identify and link each CRM account to its corresponding company
profile in our database. Once these connections are established, we continuously sync the
most current and comprehensive company information directly into the customer's CRM
system.
This integration delivers value in two key ways:
1. 2. It keeps existing information fresh and accurate
It augments CRM records with additional data points that customers may not have
captured independently.
The success of the Enrich service hinges on the accuracy of our matching process. Precise
matching is critical - if we incorrectly link a CRM record to the wrong company in our database,
customers receive irrelevant information that provides no value. Similarly, even correct
matches are only useful if our underlying company data is current and accurate. Outdated
information leads to wasted efforts and missed opportunities when sales teams attempt to
engage prospects using incorrect contact details or obsolete company information.
zoominfo.com PUBLIC 1
Scenario
Let’s imagine that we have been receiving feedback from our Customer Success team
regarding increasing concerns about matching performance from a variety of customers during
recent quarterly business reviews. Suppose that our customer health metrics have been
indicating potential issues that may affect retention and competitive positioning.
Your Task
Suppose you are a Data Analyst at ZoomInfo, tasked with presenting a solution to this issue to
executives in Engineering, Data, and Sales. The goal is to understand what is driving customer
complaints and to provide data-driven recommendations to improve customer satisfaction
and competitive positioning.
You are free to design the analysis however you see fit, using any tools at your disposal. Be
prepared to present your findings with data to support your recommendations.
Guidelines
- Time Spent: Please spend no more than ~ 3 hours on this assignment.
- Tools: Use whatever analytical tools you're most comfortable with
- Format: Present your analysis and recommendation in any format you feel is best
Be Prepared to Discuss:
- How you designed this analysis
- Where and how you leveraged AI
- Any code/tools used to reach your conclusions
- Your recommendation
Data Provided
Six datasets containing customer CRM data, ZoomInfo's company database, matching results,
customer health metrics, support feedback themes, and manual validation results.
zoominfo.com PUBLIC 2
Dataset Files
customer_crm_accounts.csv
CRM company records for a sample of tenants
zoominfo_companies.csv
The dataset of companies pulled from ZI's database
matching_results.csv
Outputs of the matching between CRM record and ZI data. Included is a confidence score that
shows the match confidence (0-100)
customer_health_metrics.csv
Customer satisfaction and business metrics along with the Net Promoter Score (NPS) which
ranges from lowest to highest 0-10 (measures satisfaction)
support_feedback_themes.csv
Categorized themes from customer support interactions
match_validation_sample.csv
Results from ZoomInfo's internal research team, which periodically conducts manual validation
of algorithm matches through independent verification methods to assess actual matching
accuracy
Key Terms
- Tenants: ZoomInfo’s direct customers
- CRM Accounts: Our tenants’ customers are referred to as CRM accounts for the
purposes of this exercise
- NPS (Net Promoter Score): Measure of how likely a customer is to recommend ZI to
others, on a scale from 0 to 10
- ZoomInfo Customer Segments:
- SMB - Small Business
- MM - Mid Market
- ENT - Enterprise
downloadable PDF [Data Analysis Case Study Prompt.pdf](https://github.com/user-attachments/files/24065260/Data.Analysis.Case.Study.Prompt.pdf)
