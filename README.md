# ticketsense-capstone1
TicketSense: an LLM order desk for an online shop that classifies customer messages, resolves order requests with a tool-using agent, verifies replies, and runs as a FastAPI service.

# TicketSense: an LLM order desk for Kartly

Capstone 1 project. Kartly is the online shop in the assignment.

## What it does
Labels customer messages with an intent
Resolves order requests with a tool-using agent
Verifies each agent reply before it is sent
Passes doubtful cases to a human
Runs as a FastAPI service

## Results
Measure success and Results

Intent accuracy (TEST, gpt-oss-120b), 0.917 
Agent action accuracy (32 tickets), 0.875
Unverified facts sent 0
Policy violations 0
Cost per 1,000 tickets (gpt-oss-20b) 0.075 dollars
Cost per 1,000 tickets (gpt-oss-120b) 0.181 dollars
API tests 5/5 

## How to run
Open "ReferenceNotebookForProject.ipynb"in Google Colab, add a `GROQ_API_KEY` secret and choose Runtime > Run all.
