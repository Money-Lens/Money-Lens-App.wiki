### Commit log description message:

"Feature-UserStory and description of task"
eg. "implemented login form fields and buttons for UI"
for feature (Authentication System), user story (Login), subtask (Login UI)

### Branches:

main - final submission

develop - working branch

feature - a branch for each feature

### Name Conventions

| Identifier Type | Rules | Examples | 
|-------|-------|-------|
| File Names | camelCase: the first letter is lowercase and the following words are capitalized | userRoutes.js | 
| Models | Model name is capitalized followed by .model.js | Account.model.js<br>User.model.js | 
| Components | PascalCase: the first letter of each word is capitalized | CategoryPieChart.tsx<br>Greeting.tsx | 
| Methods | camelCase: the first letter is lowercase and the following words are capitalized | getMonthlySpending()<br>updateSavingGoals() |
| Variables | camelCase: the first letter is lowercase and the following words are capitalized | let totalSpent<br>let oldestTransactionDate |
| Constants | camelCase: the first letter is lowercase and the following words are capitalized<br>or<br>snake_case: words are separated by underscores ( `_ `) and all letters are typically lowercase | const balance<br>const authToken | 


### Project Structure

```bash
Money-Lens-App/
├── backend/
│   ├── logic/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│
├── /documentation
│   ├── architecture/
│   │   ├── sequence-diagrams/
│   ├── meeting-minutes/
│   ├── resources/
│
├── frontend/
│   ├── public/
│   ├── src/app/
│   │   ├── assets/
│   │   │   ├── styles/
│   │   │   ├── utilities
│   │   ├── components/
│   │   ├── config/
│   │   ├── pages/
│   │   │   ├── analytics/
│   │   │   ├── dashboard/
│   │   │   │   ├── components/
│   │   │   ├── forgot-password/
│   │   │   ├── goals/
│   │   │   ├── plaid-setup/
│   │   │   ├── signup/
│   │   │   ├── transactions/
│
└── tests/
    ├── unit/
    ├── integration/
    ├── acceptance/
```