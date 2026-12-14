# CineRules | Explainable Movie Recommendation System

CineRules is an academic expert-system prototype that recommends movies using explicit **IF–THEN production rules** and forward chaining. It demonstrates how a rule-based system can filter and rank options while explaining why a recommendation was made.

## Highlights
- Considers preferences such as age suitability, mood, genre, language, group, showtime, budget, and duration.
- Filters out movies that do not meet key constraints.
- Scores and ranks the remaining sample movies.
- Explains recommendations through the rules that fired.
- Includes a browser interface and a Python command-line version.
- Demonstrates show selection and a simulated booking flow.

## Tech stack
Python · HTML · CSS · JavaScript

## Project files
- `index.html` — self-contained browser application.
- `movie_recommender.py` — Python CLI implementation.

## Run the project

**Browser version:** open `index.html` in a modern browser.

**Python version:**
```bash
python movie_recommender.py
```

## How the recommendation flow works
1. Collect user preferences.
2. Apply eligibility and constraint rules.
3. Use forward chaining to evaluate applicable rules.
4. Score and rank matching sample movies.
5. Show the recommendations with explanations.

## Scope and limitations
This is an educational prototype. Movie information, ratings, prices, and showtimes are sample data. Seat availability and booking confirmation are simulated locally; the project does not connect to live cinema inventory or process payments.

## Author
**Utkarsha Doke**
