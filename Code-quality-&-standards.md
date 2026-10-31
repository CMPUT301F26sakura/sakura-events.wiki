Topic | Standard
-- | --
For graphical design elements | Use variables for commonly repeated components. EX: For font size, font style, color, etc..., use a single variable that every instance will refer back to. This allows us to update the one variable and have the entire app update to stay consistent. It also makes enabling some of the wow factors easier as we can target the variables.
Single line if statements | TBD
Date formatting | Dates will be stored as strings following the ISO 8601 format. That is "YYYY-MM-DD" as numbers. Eg: "2026-10-31" for october 31st, 2026.
Story points | For this project story points range from 1 to 6. Time and difficulty increase as the number increases. Generally, 1-2 represents easy tasks, 3-4 represents medium difficulty tasks, and 5-6 represents hard tasks. If a task is easy but not so quick compared to other easy tasks, then it would get a 2. A hard task that is generally quicker to accomplish than other hard tasks gets a 5.
Naming convention: Classes | Classes will use PascalCase (where the first letter of every word is capitalized)
Naming convention: Functions| Functions will use camelCase (where the first word is left lowercase and the first letter of all the remaining words are capitalized)
Naming convention: Variables | variables will use snake_case (where all letters are lower case and words are separated by underscores).
Class properties: Privacy | The default visibility for class properties is private. This is just the default, there can and will be situations where a property should be public. This also means the use of getters and setters for interacting with these private properties.