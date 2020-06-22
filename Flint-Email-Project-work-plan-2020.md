# work plan for the year
## will update periodically


**By end of Spring 2020:**
* All of us comfortable with what the data is, where, how to get to it
* Mongodb and all objects up on AWS
* Front end to mongo db, ideally web form to start querying
* If not, able to access/query data in notebooks.
* Also, entity extraction, listing people and places and starting to map their relationships outside of archive
* Custom entity extraction: train ML to extract topic modeling. Building email index 
* Topics that are more complex than just key words, need humans to find
* “what are they talking about” labelling 

HAVE ACCESSIBLE DATA
* Ideal case, doing data visualization to accomplish further processing (ie not to do research)
* we want only rendered visualizations-- Nothing interactive/browser-based right now

To be written:
(in order to do the above, what needs to be done?)
1 Possible project to do Classification at the level of the bookmark, full taxonomy of all the different presentations of an email
“here’s the shape of what a bookmark can look like in this data”
go through and prob some stat sig # of emails we’re looking at to make sure standard (prob several hundred)
Great to get a representative example as well as “edge cases,” “here was a tricky one”. 

2 Can do Simple named entity extraction from the whole dataset and generate a list of entities: people, organizations, 
cross reference with the “character sheet” on google drive to make an authoritative record, also deq org chart, create classifications around each person: what organization do they belong to, ideally who they work for and supervise, if anyone, what email format is associated with them, etc
(I can’t find the contemporaneous DEQ org chart from 2014-2015 yet—I found the URL where the most recent is uploaded but I don’t know how to find older URLS under that branch https://www.michigan.gov/documents/deq/deq-orgchart-odwma_511845_7.pdf. I also have DEQ chart from 2017 in my notes—it’s uploaded to google drive now. I’ll keep looking.

Added April 2020:
* Process documentation started in Github Wiki and developing workflow for “issues” etc
* Time stamp regex’s created from by-hand email analysis, and they work
* Other by-hand analyses as needed to check formatting etc
* Starting to work from data subset (DEQ14 for now) to test processes.

**By end of Summer:**
* Further processing of data 
* Classifying data
* Structuring the dataset (adding parent threads)
* Reducing duplicates: Is this ML or brute force regular expression paring down 
* Extract entire emails?
* have a visualizable dataset to make a coherent timeline or network graph



Added April 2020:
discuss what we want to be able to do by spring 2021 so we can start building what we need to have ready. We could still be in data wrangling phase in spring 2021

**By end of Fall:**
* Trying it and troubleshooting 
* Starting initial research queries and analysis
* Solid visualizations
* Digestible format that tells a format and story
* Build the app for easier access to look at the data and also to code it/annotate it
* Look at examples, what do we need it to do


