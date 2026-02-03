# Research Agent Workflow

AI-powered research agent that automatically gathers information from Wikipedia and web sources, processes it through multiple AI models, and saves structured results to Google Sheets with PDF export.

## Workflow Overview
<img width="1654" height="294" alt="image" src="https://github.com/user-attachments/assets/ae5df9fb-a52c-42cf-9c57-0321b5effda5" />

## Nodes Used
- On form submission (trigger)
- Query Refiner (OpenAI)
- Wikipedia
- Research Manager (OpenAI)
- AI Agent
- HTTP Request
- Google Sheets (Create, Search, Delete)
- Code in JavaScript
- Convert HTML to PDF

## How It Works
1. User submits a research query via form
2. Query Refiner optimizes the search terms
3. Fetches data from Wikipedia and web sources
4. Research Manager synthesizes the information
5. AI Agent processes and structures the output
6. Results saved to Google Sheets + PDF export

## Setup
1. Import workflow from the link above
2. Configure credentials:
   - OpenAI API
   - Google Sheets
3. Activate and submit your first query
