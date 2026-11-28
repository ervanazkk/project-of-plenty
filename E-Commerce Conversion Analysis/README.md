# E-Commerce Conversion Funnel & User Behavior Analysis

## Project Overview

This project analyzes e-commerce event data to understand user behavior throughout the purchasing journey and identify potential conversion bottlenecks.

Using SQL queries in Google BigQuery, event-level data was prepared for analysis and visualized through an interactive Looker Studio dashboard.

The project focuses on conversion funnel performance, traffic sources, landing pages, device categories, and key e-commerce metrics.

## Project Objectives

- Analyze user progression through the e-commerce conversion funnel.
- Identify stages where substantial user drop-offs occur.
- Examine purchasing behavior by traffic source, landing page, and device category.
- Monitor sessions, purchases, revenue, and purchase conversion rate.
- Create an interactive dashboard that supports exploration through filters.

## Tools & Technologies

### Google BigQuery

- SQL querying and preparation of e-commerce event data
- Event-level analysis and aggregation of performance metrics
- Preparation of data for conversion funnel visualization

### Looker Studio

- Interactive dashboard development
- KPI reporting and data visualization
- Date-range and traffic-source filtering
- Conversion funnel and behavioral analysis

## Analysis Workflow

### 1. Data Preparation

E-commerce event data was queried and organized using Google BigQuery.

Relevant user actions were selected and prepared for conversion funnel analysis and dashboard reporting.

### 2. Conversion Funnel Analysis

The purchasing journey was examined through the following stages:

1. Session start
2. View item
3. Add to cart
4. Begin checkout
5. Add shipping information
6. Add payment information
7. Purchase

The funnel was visualized to compare progression between stages and highlight potential drop-off points.

### 3. Interactive Dashboard

A Looker Studio dashboard was developed featuring:

- KPI Cards: Revenue, session starts, purchases, and purchase conversion rate
- Conversion Funnel: User progression through purchasing stages
- Top Landing Pages: Session distribution across entry pages
- Purchases by Traffic Source: Comparison of purchasing activity across acquisition channels
- Sessions by Device Category: Device-based session distribution
- Sessions Over Time: Changes in session activity over the reporting period
- Interactive Filters: Date range and traffic source

## Key Findings

### 1. Conversion Funnel Drop-Offs

The conversion funnel revealed substantial differences between early-stage engagement and completed purchases.

This highlighted the importance of examining where users leave the purchasing journey and investigating potential barriers to conversion.

### 2. Purchase Conversion Performance

The dashboard displayed approximately 354.9K session starts, 4.7K purchases, and a 1.3% purchase conversion rate for the selected reporting view.

These figures provide a starting point for evaluating the relationship between site activity and completed purchases.

### 3. Traffic Source and Landing Page Analysis

Landing-page sessions and purchasing activity by traffic source were visualized to support comparisons between different entry points and acquisition channels.

### 4. Interactive Exploration

Date-range and traffic-source filters made it possible to examine e-commerce performance under different reporting conditions.

## Challenges & Solutions

### Challenge 1: Transforming Event Data into Funnel Stages

Problem: Converting event-level e-commerce data into meaningful purchasing stages and comparable funnel metrics.

Solution: SQL queries were used to prepare relevant events and derive metrics suitable for visualization in Looker Studio.

### Challenge 2: Dashboard Filtering and Funnel Visualization

Problem: Managing the structure of funnel data and configuring interactive filters within Looker Studio.

Solution: SQL outputs and the underlying data structure were reviewed and adjusted to support the dashboard's visualization requirements.

## Business Recommendations

- Investigate the stages with the greatest conversion drop-offs to identify possible usability or checkout barriers.
- Compare conversion performance across traffic sources to inform acquisition analysis.
- Examine landing pages with substantial traffic but weaker purchasing outcomes.
- Review device-level performance to identify opportunities for improving the user experience.
- Monitor funnel metrics over time to evaluate whether changes correspond with improved conversion.

## Project Outcome

The project transformed raw e-commerce event data into an interactive reporting tool for exploring purchasing behavior and conversion performance.
