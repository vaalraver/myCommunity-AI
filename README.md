# myCommunity-AI
Project for BigQuery AI+Kaggle
myCommunity AI Votes for BigQuery AI


The Problem

The delivery of services by municipalities in South Africa is, and has always been, a major problem. Municipalities receive thousands of complaints and feedback entries (e.g. calls, emails, social media, surveys). The data is messy, unstructured - lots of free-text complaints, duplicates, and unclear patterns. This makes it hard for decision-makers to identify what the top community issues are, and where to act first. myCommunity is an AI-powered municipal analytics platform that analyses citizen feedback from multiple sources to generate actionable insights for decision-making.

The Solution

In this project we introduce myCommunity. This solution employs BigQuery's built-in Generative AI capabilities to:

Ingest residents’ feedback data (structured and unstructured data).
Classify complaints into categories (e.g. electricity, water, refuse collection, potholes, etc).
Summerise messages into digestible, human-readable reports.
Highlight trends (e.g. “Most complaints this week were about water cuts in the north of Johannesburg”).

Core Objectives

To aggregate feedback from municipal databases and social media platforms;
Analyse sentiment, and categorise issues, and identify hotspots;
To generate weekly digests with actionable recommendations.
Visualise trends, patterns, and geographic clusters of municipal issues;
To automate the entire pipeline from data ingestion to generating insights.

The stakeholders that would benefit from this project are:

Municipal leadership (mayors, municipal managers, councilors).
Community organisations and NGOs – to see what the residents are complaining about, and where.
Citizens / residents – to see that their feedback is heard.
Journalist or oversight bodies to monitor accountability and service delivery. 



Technical Architecture Overview

   ┌─────────────────────────────────────────────────────────────────────────────┐
   │                        myCommunity votes for BigQuery                       │
   │                              ARCHITECTURE                                   │
   └─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────┐          ┌─────────────────────┐           ┌─────────────────────┐
│   DATA SOURCES      │          │    PROCESSING       │           │     OUTPUTS         │
│                     │          │                     │           │                     │
│   Municipal DBs     │          |   Data Pipeline     │           │    Analytics        │
│   Twitter/X         │  ────▶  |   PII Redaction      │  ────▶   |    Hotspot Maps     │
│   Facebook          │          |   Quality Checks    │           │    AI Digests       │
│   Instagram         │          │   Categorization    │           │    Trend Reports    │
│   YouTube           │          │   Sentiment Anal.   │           │    Alert Systems    │
│   WhatsApp          │          │   Geo-clustering    │           │   Public Messages   │
│   Telegram          │          │                     │           │                     │
│   LinkedIn          │          │                     │           │                     │
│          
│     
└─────────────────────┘          └─────────────────────┘           └─────────────────────┘
           │                              │                                   │
           ▼                              ▼                                   ▼
┌─────────────────────┐         ┌─────────────────────┐            ┌─────────────────────┐
│   INFRASTRUCTURE    │         │   AI/ML SERVICES    │            │    STAKEHOLDERS     │
│                     │         │                     │            │                     │
│    Google Cloud     │         │   BigQuery ML       │            │    Municipality     │
│    BigQuery         │         │   Vertex AI         │            │    Citizens         │
│    Cloud Storage    │         │   Classification    │            │    Media            │
│    IAM & Security   │         │   Sentiment Model   │            │    Contractors      │
│    Monitoring       │         │   GIS Analytics     │            │                     │
└─────────────────────┘         └─────────────────────┘            └─────────────────────┘
