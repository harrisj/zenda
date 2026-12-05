# Zenda

Zenda is a new open-source template for journalistic projects. Inspired by the [evolving framework](https://github.com/harrisj/doge_track) behind [Doge Track](https://dogetrack.info/), it is meant to be a data collection tool that is able to handle ambiguous situations and adapt to adding new types of data when you don't have the time for formal structual analysis.

## Project Goals

One of the interesting aspects of the DOGE Track project is how it has changed over the past few years as I have learned more and needed to track more of DOGE's activities. Originally, it was just a single YAML file with some notes for each agency. Over time, I have needed to track the activities of specific people and their access to systems and changing positions at various agencies. For a long time, I simply relied on making edits to the YAML, building them out like I might add more rooms to a house over time. Eventually though, I needed it to be more consistent if I wanted to do things like build a website, so I added schemas and scripts for validating the data. It's still a very highly bespoke project, but it makes me wonder if it would be a good start for something more generally useful.

This project Github repo that can be used as a template for people who want to make their own projects to collect data that is difficult to obtain, usually because the government doesn't want you to have it. Specifically, I expect that this project will contain the following components:
1. A structure for schema and data similar to [DOGE track's data](https://github.com/harrisj/doge_track/tree/main/data), but generalizable to define entities and their relationships.
2. A collection of standardized representations/types for dealing with fuzzy data. For instance, the [EDTF](https://www.loc.gov/standards/datetime/) format for fuzzy dates or `span` that might capture a person's time at a specific organization, etc.
3. An opinionated information design on how to collect data, that prioritizes sourcing and estimations of confidence. The idea is to provide a series of best practices on how to represent and track fuzzy data over time.
4. The ultimate goal is a database, but the database should not be forcing the structure of the data. Rather, users should be able to use YAML as their source of truth and load the data from there.
5. A collection of LLM skills for working with the data and curating data

## Why The Name?

I've been obsessed with the idea of fuzzy data for a long time. Much like the government forms that existed before computers, databases and programming languages assume a messy world can be reduced to exact values -- a boolean is true or false or a date is always a month, day and year. But what if the boolean could also be a _maybe_ or a _reportedly true_? I wrote an essay in 2015 about [the challenges of trying to impose exact software logic on a fuzzy world](https://source.opennews.org/articles/consider-boolean/) where I explored the problems of even a simple boolean to capture information about political prisoners where the government is not sharing it. I chose to use the country of Ruritania from the [Prisoner of Zenda](https://en.wikipedia.org/wiki/The_Prisoner_of_Zenda) rather than the real location of Guantanamo Bay. Thus, Zenda as a name for this.

## What About...?

There are some good questions is if I'm just reinventing some things that already exist?
- Obsidian/Roam??
- Scrivener?
- Wikis??
- Datasette??
- LLM analysis of document collections?

## Technical Expectations

- Not expected to be an experienced programmer
- Able to use git for version control
- Able to run things from a command-line
- Able to edit text files (ideally with an IDE)


## LLM-Optional

At its core, this will be a technical project built on top of schemas, scripts and databases. There should be nothing to stop technical coders from working with the framework at that level.

However, I know it can be a lot for the average person to handle. While I do have massive doubts about if LLMs are practical or moral in many cases, they are extremely useful in the narrow scope of software developement like here. Therefore, I would like to create a set of Agent skills for maintaining aspects of the database. For instance, one skill might create or reconcile schema from analyzing the YAML files in the repository, while another might create a script to load data into a database. While I can't really enforce this, I would hope that LLM users either use [models hosted on their own machine](https://github.com/harrisj/local-llm-stack) or one of the ethical hosting providers like the [Inference Coop](https://inference.coop). 

There are also places where LLM usage will never be allowed or supported. Remember, the LLM is not alive. It is not a coworker. It is not accountable for its mistakes and its apologies are simulations of contrition. This proejct will avoid using LLMs for certain situations where their risks of confabulation are too dangerous:

1. Extracting data from sources: you can use a LLN to help write a script to pull data from a source. You should never use the LLM directly to extract data unless you are willing to review everthing.
2. Citing sources: you can use a LLM to help search, but ultimately it is up to you to find sources and construct the citation.
3. Deriving exact conclusions: LLMs are prone to generating analyses that are confidently certain about their conclusions. This is very messy data, any other data derived from it (like averages, etc.) must be suitably caveated.
4. Writing research plans: I don't really have a way of enforcing this, but come on. Writing is thinking, and if you hand that off to the LLM, you are no longer driving the investigation.
5. Doing your homework: do not ask the LLM to explain a particular murky domain (eg, DOGE, prisoner populations) to you like you're 5. You have to do the homework if you want to understand the data.
6. Agent swarms: I know the fad among software developers is to create agent swarms and other workflows where groups of agents hand off tasks and are overseen by other agents. This may work in situations where it is possible to test the quality of their work (eg, the final code passes all tests), but it's a recipe for creating errors that are compounded by further stages of processing
7. Sensitive data: this data could possibly include different types of [Personally Identifiable Information (PII)](https://www.dol.gov/general/ppii). It should go without saying, but any data flagged as sensitive should not be shared with agents who might upload it to external servers.
8. You don't want to use them: as mentioned above, the agents should never create functionality that requires users to run a LLM. The LLM itself should just be a different way for working with the existing tools.


**LLM Disclosure:** I do expect to use a local LLM stack as part of my coding on this project, especially where it can help with stuff that is just too tedious but that I can check its work (eg, creating tests). I will not use it for making architectural decisions or writing content for people (as this README.md makes obvious). Agents may create additional files for agents to read, but these will be suitable named or annotated.

## Organizational Details

DOGE Track has always been a one-man show; while I'm proud of its successes, that also explains many of its flaws and limitations. I should not do this one alone, so ideally we can make this a more formal open-source project. If some or all of this resonates with you, get it touch with me at mail@jacobharr.is

## Technical Details

### Fuzzy Types

### YAML-Forward Architecture

### Schema Validation

### LLM Scaffolding

## What About a Website?
