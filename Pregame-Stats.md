# Pregame Stats

## What is Pregame Stats?  What Did We Build?

Fantastic question!  Right now Pregame Stat is two things: a bespoke sports focused data platform and custom ETL system, and an analytics dashboard service to interact with the data we've stored in the platform.  Pregame stats solves two sets of problems.

The dashboard provides an easier and more customizable way to interact with sports data than any we've found so far.  It includes the following benefits:

* Functionality: It includes plenty of built-in visualizations and dashboarding tools to create reusable custom visualizations, and it integrates with other front-ends. Easy data drill-down and analysis options can help a degenerate gambler place better bets and help redditors make spicier memes.  

* Query Options: If you know SQL, your skills are useful here - SQL is built right in!  If not, a simplified, auto-complete filled query lanaguage (KQL) can you get up and running more quickly than on other platforms.  

* Queryless Dashboarding: Don't want to much about with query languages?  That's fine!  That's for real nerds!  Dashboards can be built with form-based data selectors to let users do analysis without having to learn a query language.  

* Third-party Visualizations: In addition to the standard visualization options, custom visualizations can be built right into the service using the JavaScript-based visualization grammar [Vega](https://github.com/vega/vega).  Developers and data scientists can jump right in and build their own visualizations on top of the platform without needing to deploy their own database, acquire data, build ETL infrastructure, or deploy their own site.  

* Live data import: Watch your visualizations change live, updating as events occur in-game. (Forthcoming)

* Canvas: Canvas facilitates building custom HTML pages that have segments populated automatically by queries of the data store.  Bloggers and Reddit shitposters can quickly generate pre- and post-game reports and stats based memes.

* Machine Learning: Machine learning is built into the platform, allowing users to build custom models and analysis without having to muck about in Python or really even understand much about machine learning.  Let the magic black box of AI work for you!  

The data platform provides additional features for people who want to do even more with sports data than the Kibana dashboarding service can provide. We focused on removing the headaches of data processing and management and want to let analysts focus on actually finding signal:

* Ready-to-analyze datasets: All of our data is loaded and preprocessed to ease building connections across different data sets.  We are constantly improving the data sets themselves and adding additional ones to make your analysis as easy as possible.  This will be a one-stop shop for all your sports data needs.  

* Customized ETL: Have your own data you want loaded into the system?  Hell yes, you champion analyst you.  We have a pluggable and customizable ETL system, and we can support any data you have. The platform will intelligently link it to all of our other datasets to let you integrate it into your analysis immediately.  We can support file dumps, provide APIs to push the data yourself, or act as consumers to a data stream if you're feeling fancy.  

* Powerful API: Powerful API access to all the data we provide and your own, allowing you to power your visualizations and model-building with the exact data you need with minimal effort.  Get output in JSON for throwing into Python or front end visualizations or get CSVs to throw into Excel.  If you want to build your own hockey visualization app or site, we can support that too; let our APIs and platform provide your data and put your effort into making those sexy graphs.  

* Expressive Querying: Query for the exact data you want from our platform, using either SQL or Elasticsearch's KQL query language.

* Security: Our platform is based around highly secure systems that are SOC2/3, ISO27001, and FedRAMP compliant.  We provide powerful access control policies, allowing you to keep any visualizations you create or data you upload securely your own and out of anyone else's hands.  Single-tenant architecture is available for anyone super serious.  